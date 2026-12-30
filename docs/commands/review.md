<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m review

Report what a change asks a reviewer to answer, in counted sections, writing nothing.

`m3m review <range>` reads one argument whose `..` stands somewhere other than a parent directory as a Git range, and selects the paths it names, a rename at both of its names. `m3m review --all` selects every path. A bare `m3m review`, a path, a revision without `..`, and several arguments are refused. Content is read from the working tree. A range also reads each row at its base, the commit its diff starts from, and marks it `(unchanged since the base)` where the branch did not write it, its state's last write was made neither at the base nor in the range, and every Git endpoint read the same there. A branch retirement is never compared. `proposals` and `raises` print the other rows first. On a branch, a row is marked `(new on this branch)` where the branch registered the mem, and `(changed on this branch)` where it wrote over a global state. Where a range was compared with a base, an unmarked row is a mem as mainline holds it, which the range wrote or changed.

`proposals` lists each live mem at `proposed` with an endpoint on those paths, at its stored path or where it resolved to, or that `raises` holds, whatever its content did. `raises` lists the mems with an endpoint on those paths that changed on either side, wherever the other side stands, and what `m3m drift` raises from them; over every path, what `m3m drift --all` raises. Remote content it could not read, such as a Linear field, raises nothing, and the closing `not checked:` line counts it. On a branch, `branch states` lists every live mem with a file in this repository that the branch wrote, whatever the range, each with every write behind it, oldest first. `raises` also holds what `m3m drift` would raise from the endpoints of every branch state, and a proposed branch state is in `proposals` too. A mem in two sections is printed whole once and referred to after. Text prints `raises` first, and each heading says what its section holds. The sections that hold no rows are named on one `none:` line after the others.

On a branch, `branch retirements` follows the sections. It lists every mem with a file in this repository that the branch retired, whatever the range, each with any successor and every write behind it, oldest first. It overlaps no other section, and the count of mems listed under the first line includes it.

A branch state or branch retirement whose base is no longer the global revision, or whose global state is retired, names the global state after `global=` on its row, as `m3m land` names a revision conflict, and a `stale base:` line under the first line counts them. A branch retirement that names no successor, written after mainline retired the mem, carries no `global=`. `m3m land` keeps each state that carries one on the branch until a write there covers the global state: a later write where the branch holds the global state's moved bases, as after a rebase, or a retirement that names no successor, written after mainline's.

```text
m3m review [OPTIONS] [RANGE]...
```

## Arguments

- `[RANGE]...`: One Git range, such as `main...HEAD`

## Options

- `--all`: Review every path this checkout or folder covers, rather than a range's
- `--json`: Render the result as JSON rather than text
- `--max-rows <N|all>`: Rows a list prints before it truncates; `all` prints every row.

  Mem rows one group of a text report prints before it truncates, spans one `lookup` prints, entries an `answered on this branch` section prints, rows one `status` or `review` section prints, a `review` reference to an earlier record included, and paths a `review` header lists. `all` prints every row and span. JSON is never capped.

  [default: 10]
- `--summary`: Shorten each record to its row, and say what was left out.

  Leave out differences, stored bases, and evidence, and close each report with a line naming what was left out. A row keeps its reason beside it, and a reason of more than one line continues under the row. An `answered on this branch` entry keeps its write line above its row. A status row leaves out its reason, but an unsettled endpoint keeps its candidate and the candidate's difference. A review row keeps every other line of its record, each branch write included. JSON is never shortened.
