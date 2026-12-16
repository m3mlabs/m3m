<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m link

Register a mem on one selection or more, up to eight

```text
m3m link [OPTIONS] <SELECTION>...
```

## Arguments

- `<SELECTION>...`: One selection or more, up to eight, each in a form that `--help` lists under Selections and none named twice. One records what holds of that content alone, and more record one reason about the set. Their order carries no meaning. Where each selection's claim can be checked on its own, register a separate claim for each

## Options

- `--at <AT>`: The commit to resolve content from. Naming one registers history deliberately and lifts the mainline check that HEAD holds each basis. [default: the working tree]
- `--json`: Render the result as JSON rather than text
- `--reason <REASON>`: What holds of the selected content, and what to check when it changes, in your own words. Required, except that a successor can pass `--keep-reason` in its place
- `--keep-reason`: Keep the reason of the mem `--replaces` names, after checking each of its claims against each new endpoint. A predecessor with no reason has none to keep
- `--replaces <ID>`: The mem this one succeeds, by identifier or a unique prefix with at least six hex digits. It is retired in the same registration. Needs `--expect`, and `--reason` or `--keep-reason`
- `--expect <TOKEN>`: The token of the row you read for the mem `--replaces` names. A token that no longer matches retires nothing and registers nothing

Selections: A selection is content from a source, whole or a range of its lines: a form below, followed by `:<line>` or `:<start>-<end>` for a range.

- Linear field: `linear:issue:<key or UUID>:description` or `linear:comment:<UUID>:body` or `https://linear.app/<workspace>/issue/<KEY>[/<slug>]` for an issue's description, and the same followed by `#comment-<8 hex>` for a comment's body
- GitHub field: `github:<owner>/<repo>#<number>` or `github:<node id>` or `https://github.com/<owner>/<repo>/issues/<number>` for an issue's body, `https://github.com/<owner>/<repo>/pull/<number>` for a pull request's, either optionally followed by `#issue-<id>` for its opening post, or followed by `#issuecomment-<id>` for a conversation comment's
- file: `<path>`, a `.json` file's `<path>#<pointer>` for the node a JSON Pointer names, with no range, a `.jsonl` file's `<path>:<line>#<pointer>` for that node of the record on one line, an `.xlsx` workbook's `<path>#<sheet>!<range>` for a range of its cells, as `budget.xlsx#Config!A2:B2`, or a `.docx` document's `<path>#<heading>` for the section under a heading, as `spec.docx#Data%20retention`, `<path>#"<start>".."<end>"` for its paragraphs from the one holding the first quote through the first from there holding the second, or `<path>#"<quote>"` for the one paragraph holding it, with `%22` for a `"` inside a quote; a workbook and a document take no range of lines. A path in a folder that `m3m init --folder` marked selects that folder's file in the same forms. `m3m link` and `m3m lookup` take a checkout's path in such a folder, and such a folder's path in a checkout.

A file whose path a form above would claim, or holds `://`, is named with `./` before it.

See `m3m --help` for which write answers a raise.
