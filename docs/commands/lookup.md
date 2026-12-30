<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m lookup

Return mems whose span lies in a selection: a file, a Linear field or its `https://linear.app/` link, a GitHub body or its `https://github.com/` link, or a range of the lines of one of them.

A range leads with what `m3m link` would store for it: the span, any adjustment and why, and the anchor's first and last lines, or why the selection would not register. A JSON node leads with its lines and its pointer, or why it would not register, and lists the mems on those lines. A sheet range leads with its first rows, and a passage of a document with its first and last paragraph, as `m3m link` prints them, or why it would not register, and lists the workbook's or the document's mems.

```text
m3m lookup [OPTIONS] <SELECTION>
```

## Arguments

- `<SELECTION>`: A selection, in a form that `--help` lists under Selections. A Linear field or a GitHub body is shown with its lines numbered, and a range previews what `m3m link` would store and lists the mems that meet it

## Options

- `--at <COMMIT>`: Read Git content at this commit. What is outside Git, such as a Linear field, is read as it is now. [default: the working tree]
- `--json`: Render the result as JSON rather than text
- `--max-rows <N|all>`: Rows a list prints before it truncates; `all` prints every row.

  Mem rows one group of a text report prints before it truncates, spans one `lookup` prints, entries an `answered on this branch` section prints, rows one `status` or `review` section prints, a `review` reference to an earlier record included, and paths a `review` header lists. `all` prints every row and span. JSON is never capped.

  [default: 10]
- `--summary`: Shorten each record to its row, and say what was left out.

  Leave out differences, stored bases, and evidence, and close each report with a line naming what was left out. A row keeps its reason beside it, and a reason of more than one line continues under the row. An `answered on this branch` entry keeps its write line above its row. A status row leaves out its reason, but an unsettled endpoint keeps its candidate and the candidate's difference. A review row keeps every other line of its record, each branch write included. JSON is never shortened.

Selections: A selection is content from a source, whole or a range of its lines: a form below, followed by `:<line>` or `:<start>-<end>` for a range.

- Linear field: `linear:issue:<key or UUID>:description` or `linear:comment:<UUID>:body` or `https://linear.app/<workspace>/issue/<KEY>[/<slug>]` for an issue's description, and the same followed by `#comment-<8 hex>` for a comment's body
- GitHub field: `github:<owner>/<repo>#<number>` or `github:<node id>` or `https://github.com/<owner>/<repo>/issues/<number>` for an issue's body, `https://github.com/<owner>/<repo>/pull/<number>` for a pull request's, either optionally followed by `#issue-<id>` for its opening post, or followed by `#issuecomment-<id>` for a conversation comment's
- file: `<path>`, a `.json` file's `<path>#<pointer>` for the node a JSON Pointer names, with no range, a `.jsonl` file's `<path>:<line>#<pointer>` for that node of the record on one line, an `.xlsx` workbook's `<path>#<sheet>!<range>` for a range of its cells, as `budget.xlsx#Config!A2:B2`, or a `.docx` document's `<path>#<heading>` for the section under a heading, as `spec.docx#Data%20retention`, `<path>#"<start>".."<end>"` for its paragraphs from the one holding the first quote through the first from there holding the second, or `<path>#"<quote>"` for the one paragraph holding it, with `%22` for a `"` inside a quote; a workbook and a document take no range of lines. A path in a folder that `m3m init --folder` marked selects that folder's file in the same forms. `m3m link` and `m3m lookup` take a checkout's path in such a folder, and such a folder's path in a checkout.

A file whose path a form above would claim, or holds `://`, is named with `./` before it.
