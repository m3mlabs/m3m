<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m land

Promote a branch's states to the global scope, and report each conflict: a state whose base revision is no longer the global revision, or whose global state is retired, stays on the branch, except a retirement that names no successor, written after mainline retired the mem, which leaves it and keeps mainline's retirement. Runs from any checkout; exits 3 on a conflict. A branch with no states lands nothing and succeeds, and a name that is no local or remote-tracking branch and holds no states is refused

```text
m3m land [OPTIONS] <BRANCH>
```

## Arguments

- `<BRANCH>`: The branch whose states to promote

## Options

- `--json`: Render the result as JSON rather than text
