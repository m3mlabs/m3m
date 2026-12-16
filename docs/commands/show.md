<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m show

Read one mem: its row, who registered, confirmed, and retired it, the update or land that last changed it, its reason, and where each endpoint stands in the selected snapshot

```text
m3m show [OPTIONS] <ID>
```

## Arguments

- `<ID>`: The mem identifier, or a unique prefix with at least six hex digits

## Options

- `--at <COMMIT>`: Read this repository's Git content at this commit. Remote content is read live
- `--json`: Render the result as JSON rather than text
