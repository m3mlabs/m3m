<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m discard

Remove a branch's states, leaving the global state as it is. Runs from any checkout. A branch with no states removes nothing and succeeds, and an unknown name is refused as `land` refuses it

```text
m3m discard [OPTIONS] <BRANCH>
```

## Arguments

- `<BRANCH>`: The branch whose states to remove

## Options

- `--json`: Render the result as JSON rather than text
