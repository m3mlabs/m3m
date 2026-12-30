<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m drift

Report mems where an endpoint changed after the basis or moved.

Four forms, and a bare `m3m drift` is none of them.

`m3m drift <target>...` reports the mems an endpoint of which stands at one of those files — at its stored path, or where it resolved to — or lies in another of those targets, such as a Linear field, and counts what stands outside them.

`m3m drift <range>` reads one argument whose `..` stands somewhere other than a parent directory as a Git range, and reports the paths that range names, a rename at both of its names. The range selects paths only, and their content is read where every form reads it. On a branch, it also lists `answered on this branch`: the mems on those paths whose branch state an `m3m confirm` or `m3m update` wrote, with the difference each basis took.

`m3m drift --all` reports every mem this checkout or marked folder covers. Every other form also leaves out what the checkout or folder does not cover, and counts none of it.

`m3m drift --staged` with no target reports what the change in the index reached, and counts nothing outside it. The commit hook runs it.

Git content is read from the working tree, from the index with `--staged`, or from a commit with `--at`. What is outside Git, such as a Linear field, is read as it is now, whichever Git content is read.

```text
m3m drift [OPTIONS] [TARGET]...
```

## Arguments

- `[TARGET]...`: Files that a change reached, or content outside Git, such as a Linear field, each whole, in a form that `--help` lists under Selections; or one Git range

## Options

- `--all`: Report every mem this checkout or folder covers, not what a change reached
- `--json`: Render the result as JSON rather than text
- `--staged`: Read Git content from the index, the content about to become a commit. With no target, report the paths the index changed
- `--at <COMMIT>`: Read Git content at this commit. [default: the working tree]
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
