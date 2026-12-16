<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m sync

Ask the outcome of this replica's writes that await one, then pull its log from the shared service, and print the position it reached.

Each read command pulls first, and asks when no other `m3m` holds the outbox lock. A read whose pull fails serves the replica, and says so on standard error. `m3m sync` exits 1 when the pull fails, while a write awaits an outcome, and on a store that is not a replica.

The pull of a read or a write gives each request 5 seconds, and that of `m3m sync` gives each 60, so a first pull finishes over a slow link.

Reads and `m3m sync` also upload the reports and usage this replica recorded since setup, without their text. A replica whose token is a `read` token uploads none.

```text
m3m sync [OPTIONS]
```

## Options

- `--json`: Render the result as JSON rather than text
