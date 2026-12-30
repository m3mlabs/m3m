<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m status

Report the standing of the store in four sections, and a fifth on mainline, writing nothing.

`proposed` lists the live mems nothing has ratified.

`unsettled endpoints` lists the endpoints of live mems whose lines were not found, could not be placed, or stand at another path, one row per mem: a write settles an endpoint for one mem, so an endpoint two of them share is a row under each.

`confirmed with drift` lists the ratified mems whose content has moved since, and names the report that prints where each side stands now and the difference on each side that drifted: `m3m review` over the range, or `m3m drift --all` over what this checkout or folder covers.

`duplicate groups` lists live mems whose sides stand at the same passages, whichever side holds which, one row per group: each side resolves to the same lines of one file, the same node of a JSON file, the same range of a sheet, or the same paragraphs of a document, or is the same Linear field or GitHub body. A row names each passage's lines where a member anchors them, a sheet range as it is selected, and a document's paragraphs as `¶3-8`. Two groups can name the same files over different passages, so read each reason before retiring a member.

On mainline, `unlanded branches` follows, whatever the range: each of this repository's branches that holds states nobody landed or discarded.

Each section that holds rows leads with its count, and one `none:` line after them names the sections that hold none, so every section shows it was checked. `--max-rows` caps the rows each section prints, while its count still names the whole of it, and `--summary` drops the reasons, the evidence, and the stored bases, and keeps each candidate.

```text
m3m status [OPTIONS] [RANGE]
```

## Arguments

- `[RANGE]`: A Git range. Every section but `unlanded branches` is then restricted to the mems with an endpoint on the paths it names, at a stored path or where the endpoint resolved to. Without it, every mem this checkout or folder covers

## Options

- `--check`: Exit 3 when the lines of an endpoint in `unsettled endpoints` were not found or could not be placed — broken, missing, ambiguous, or unreadable — or its text was erased. An endpoint that resolved at another path is reported and passes: its content is where it was, and `m3m update` settles the address
- `--json`: Render the result as JSON rather than text
- `--max-rows <N|all>`: Rows a list prints before it truncates; `all` prints every row.

  Mem rows one group of a text report prints before it truncates, spans one `lookup` prints, entries an `answered on this branch` section prints, rows one `status` or `review` section prints, a `review` reference to an earlier record included, and paths a `review` header lists. `all` prints every row and span. JSON is never capped.

  [default: 10]
- `--summary`: Shorten each record to its row, and say what was left out.

  Leave out differences, stored bases, and evidence, and close each report with a line naming what was left out. A row keeps its reason beside it, and a reason of more than one line continues under the row. An `answered on this branch` entry keeps its write line above its row. A status row leaves out its reason, but an unsettled endpoint keeps its candidate and the candidate's difference. A review row keeps every other line of its record, each branch write included. JSON is never shortened.
