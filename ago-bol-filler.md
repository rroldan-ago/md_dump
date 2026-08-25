# `app/` — module reference

Eight modules, ~56 KB. Each has one job and depends only on the ones below it.

```
handler.py     HTTP entry point: auth, routing, request/response shapes
  ├── storage.py    fetch template/mapping/export; publish output to S3
  ├── sources.py    monday.com export  ->  header + data rows
  ├── mapping.py    rows + form answers ->  {pdf field: value}
  └── compose.py    paging, filenames, warnings
        └── pdfform.py   the actual AcroForm reading and filling
config.py / errors.py are leaves; everything imports them.
```

`cli.py` at the repo root skips `handler.py` and `storage.py` and calls
`sources` → `mapping` → `compose` directly. That is why nothing below
`handler.py` imports `boto3`, and why the whole pipeline is testable with no
AWS access.

---

## Request lifecycle

A `fill` request, end to end:

```
POST /  {"action":"fill", "mapping":"bol", "source_url":"...", "context":{...}}
   │
   ├─ handler._check_auth        constant-time X-API-Key compare        -> 401
   ├─ handler._load_mapping      S3 mappings/bol.json -> Mapping()      -> 404/400
   ├─ handler._rows_from         storage.download -> sources.parse      -> 422
   ├─ compose.render
   │    ├─ pdfform.field_names   what the template actually has
   │    ├─ Mapping.validate_against    typo'd field name                -> 422
   │    ├─ chunk_rows            5 rows per page
   │    ├─ Mapping.header_values header + form_inputs + lookups         -> 400
   │    ├─ Mapping.row_values    one chunk -> its slot fields
   │    └─ pdfform.fill × pages, then concatenate
   └─ storage.put_output         S3 + presigned URL
   
{"ok":true, "url":"https://...", "page_count":1, "flattened":false, ...}
```

---

## `config.py`

Environment variables, read once at import. No logic.

| Variable | Default | Purpose |
| --- | --- | --- |
| `API_KEY` | *(none)* | Shared secret. Absent ⇒ every request 500s |
| `BUCKET` | `""` | S3 bucket. Empty ⇒ bundled files only (CLI/tests) |
| `TEMPLATE_PREFIX` | `templates/` | |
| `MAPPING_PREFIX` | `mappings/` | |
| `OUTPUT_PREFIX` | `outputs/` | |
| `PRESIGN_TTL_SECONDS` | `86400` | Download link lifetime |
| `MAX_ROWS` | `100` | Rejects oversized exports |
| `MAX_SOURCE_BYTES` | `26214400` | Download cap |
| `DOWNLOAD_TIMEOUT_SECONDS` | `30` | |

`LOCAL_TEMPLATE_DIR` / `LOCAL_MAPPING_DIR` point at the bundled copies used
when S3 has no such key.

## `errors.py`

`ServiceError` carries a `status` and an optional structured `detail`;
`handler` turns it into `{"ok": false, "error": ..., "detail": ...}` with that
status. Anything else becomes a 500 with the traceback in CloudWatch only.

| Class | Status | Raised when |
| --- | --- | --- |
| `BadRequest` | 400 | Malformed request or mapping config |
| `Unauthorized` | 401 | Bad `X-API-Key` |
| `NotFound` | 404 | Template or mapping missing |
| `SourceError` | 422 | Export unreachable or unparseable |
| `TemplateError` | 422 | Mapping references fields the PDF lacks |

The 4xx/422 split matters in Zapier: 4xx means *your config or input is wrong*
and the response says which; 500 means a bug.

---

## `sources.py` — reading the export

`parse(data, key_column, filename="", sheet=None, scan_rows=15)`
→ `(columns, rows, meta)` where `rows` is a list of `{column: str}`.

monday.com exports are not clean tables:

```
row 1   ACTIVE: MONDAY WIP        <- board title
row 2   Routed-Carrier Assigned   <- group name
row 3   Name | ACCOUNT | ...      <- the real header
row 4   A    | BRAND A | ...      <- data
row 5   B    | BRAND A | ...      <- data
row 6        |         | 126 ...  <- group totals, key column blank
```

So:

- **`sniff_format`** identifies xlsx by the `PK\x03\x04` zip header, not by
  filename — Zapier file URLs frequently carry no usable extension.
- **`find_header_row`** scans for a row containing `key_column`, falling back
  to the widest row in the window. Never assumes row 1.
- **Aggregate rows are dropped** by testing `key_column` for emptiness, and
  counted in `meta["skipped_aggregate_rows"]` so silent loss is visible.
- **`_cell`** normalises: datetimes → ISO (`…T00:00:00` trimmed to a date),
  whole floats → ints (`66.0` → `"66"`). Everything downstream is a string.
- Duplicate/blank column headings are deduplicated so every column is
  addressable.

`meta`: `format`, `header_row`, `column_count`, `row_count`,
`skipped_aggregate_rows`.

---

## `mapping.py` — config to field values

The largest module and the one you will edit most. Nothing here touches PDFs;
it turns data plus form answers into a `{field name: string}` dict.

### The value spec

Every field's value is described by a spec — a bare string is shorthand for
`{"source": "column", "column": "..."}`.

**Sources**

| Source | Reads from |
| --- | --- |
| `column` | One column of a row (`"row": n` selects which, default first) |
| `constant` | A literal `value` |
| `today` | Current date, `format` strftime |
| `sum` / `count` / `distinct` | Aggregates over every row |
| `join` | Distinct values of a column, `separator`-joined, optional `limit` |
| `template` | `"{Col A} - {Col B}"` — several columns into one field |
| `context` | A per-request value by `key`, with optional `default` |
| `blank` | Nothing (documents an intentionally empty field) |

**Extractors**, applied in order — regex → split → slice — before the transform:

| Key | Example | Result |
| --- | --- | --- |
| `split` | `{"on": ",", "index": 0}` | first piece; `index` may be negative or `"last"` |
| `split` (range) | `{"on": ",", "from": -3}` | last three, rejoined |
| `regex` | `{"pattern": "(\\d+)/", "group": 1}` | first capture group |
| `slice` | `[0, 5]` | characters 0–5 |

Two fields taking the same column with different `index` is how one column
feeds two boxes. `on_miss` controls a failed extraction: `blank` (default),
`passthrough`, or `error`.

**Transforms**: `text`, `upper`, `lower`, `title`, `date`, `number`,
`integer`, `currency`. Unparseable values pass through unchanged rather than
being lost.

### The `Mapping` class

`__init__` validates aggressively — a bad config fails at load, not on a
document someone signs. Keys beginning `_` are comments at every level.

| Section | Attribute | Meaning |
| --- | --- | --- |
| `source` | `key_column`, `sheet`, `scan_rows` | How to parse the export |
| `header` | `header` | Field → spec, computed once from all rows |
| `rows` | `row_columns`, `rows_per_page` | Repeating slots; each role lists its field names explicitly |
| `form_inputs` | `form_inputs` | One form answer → several fields |
| `lookups` | `lookups` | A form answer as an ID into a table → a block of fields |
| `pages` | `page_number_field`, `page_format` | Page numbering |
| `output` | `filename_template`, `flatten` | `flatten` defaults to **false** |
| `warnings` | `warn_rules` | Non-fatal checks |

Row slots are listed by name rather than generated from a pattern because this
template has none: `" PKGSRow1"` has a leading space and `WEIGHTRow6` is the
weight grand-total cell, not a sixth row.

**Key methods**

- `validate_against(template_fields)` — rejects field names the PDF lacks, and
  row columns with fewer slots than `rows_per_page`.
- `_check_field_conflicts()` — refuses a config where `header`, `form_inputs`
  and `lookups` all claim one field. Silent precedence would leave the losing
  entry looking correct while doing nothing.
- `header_values(rows, today, context)` — header specs, then `form_inputs`,
  then `lookup_values`. Raises if a `required` input is absent.
- `lookup_values(context)` — resolves each ID against its table
  (case/whitespace-tolerant). An unknown ID raises with the valid options
  listed, unless `on_missing: "blank"`.
- `row_values(chunk, context)` — one page's rows onto their slot fields.

---

## `pdfform.py` — the PDF itself

The only module that knows about PDF internals. Every step exists for a reason
found by testing against the real template; changing the order reintroduces a
specific bug.

`fill(template_data, values, flatten=True, rename_suffix="")` → bytes

1. **`_reset`** clears all field state. This template ships with five
   PALLET/SLIP boxes checked and stale radio selections, which would otherwise
   appear on every BOL.
2. **`update_page_form_field_values`** sets values and builds appearance
   streams — but never with pypdf's `flatten=True`.
3. **Flattened path — `_stamp`**: paints each widget's appearance into the page
   under a *unique* XObject name. pypdf names it `/Fm_<field>`, so radio
   siblings collide and every option renders checked. Skips `/Off` buttons and
   empty text fields so no boxes appear that the printed form lacks. Merges the
   content stream **once per page** — per widget is quadratic and takes minutes.
   Then drops the `/AcroForm`.
4. **Editable path — `_fix_buttons`**: forces `/V` and `/AS` from the mapping,
   because pypdf writes a radio's `/V` as a text string that viewers cannot
   match to a state. Deliberately does **not** set `/NeedAppearances` — that
   makes Preview discard radio appearances entirely.
5. **`_rename_fields`** (editable, multi-page only) suffixes every field name
   per copy. Live fields sharing a name share a value, so page 2 would
   otherwise overwrite page 1.

`inspect(data)` returns `{name, type, page, widgets, states, rect}` per field —
`states` lists a button's real "on" values, which are rarely just `/Yes`.
`concatenate(parts, flatten)` joins the per-page copies.

---

## `compose.py` — orchestration

`render(template_data, mapping, rows, today, now, flatten, context, overrides)`
→ `(pdf_bytes, meta)`

Validates, chunks rows into pages, builds each page's values (header repeats on
every page; row values differ; page numbers per page; `overrides` applied last
and to every page), fills, concatenates.

- **`build_filename`** substitutes `{timestamp}`, `{date}`, `{pages}`,
  `{rows}`, and any column of the first row; strips characters that break
  SharePoint and Outlook attachment names.
- **`collect_warnings`** returns non-fatal notes — `distinct_over` (more
  commodities than the form has slots) and `required_columns` (blank cells).
  Surfaced so truncation is never silent.

`meta`: `page_count`, `row_count`, `rows_per_page`, `flattened`, `warnings`,
`filename`.

---

## `storage.py` — I/O

Templates and mappings resolve **S3 first, bundled copy second**, which is why
changing either is an upload rather than a redeploy. `boto3` is imported lazily
inside `s3()`, so nothing here breaks the CLI or the tests.

| Function | Notes |
| --- | --- |
| `read_template(name)` | Bare name, `s3://`, or `https://` (the upload case) |
| `read_mapping(name)` | Same resolution, parsed as JSON |
| `download(url)` | `http(s)`/`s3://`, reads one byte past `MAX_SOURCE_BYTES` to tell "at limit" from "over" |
| `put_output(filename, data, run_id)` | Writes `outputs/YYYY/MM/DD/<run_id>/<file>`, returns a presigned URL |

---

## `handler.py` — the API

One Function URL, one POST, operation named by `action`. `GET` is an
unauthenticated health check.

| Action | Body | Returns |
| --- | --- | --- |
| `fill` | `source_url` **or** `rows`, `mapping`, optional `context`/`fields`/`flatten`/`template` | URL + metadata |
| `inspect_template` | `template` | Every field, type, page, states |
| `inspect_source` | `source_url` | Detected header row, columns, sample rows |

- **`_check_auth`** uses `hmac.compare_digest`, and treats a missing `API_KEY`
  as misconfiguration rather than open access.
- **`_rows_from`** accepts `rows` as JSON *or* an uploaded export. The JSON path
  is what makes the eventual monday.com-triggered workflow a Zapier rewiring
  rather than a service change.
- **`_string_map`** coerces `context`/`fields` to strings — Zapier sends numbers
  unquoted and empty answers as `null`, which must become `""`, not `"None"`.
- The response is deliberately **flat** (`url`, `filename`, `page_count`,
  `warning_text`, …) so Zapier's field mapper can see everything without
  digging into nested objects.
