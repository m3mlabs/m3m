<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m confirm

Ratify a mem as stated and set its tier to `confirmed`.

Each basis advances to the content you checked. A marked folder uses saved files. In a checkout, repository content must match HEAD on any branch. Remote sources are read live. The reason stays as stated.

```text
m3m confirm [OPTIONS] <ID>
```

## Arguments

- `<ID>`: The mem identifier, or a unique prefix with at least six hex digits

## Options

- `--expect <TOKEN>`: The token of the row you read: the mem's revision, then a part for each side saying where it stood, each after a dot. A write that finds anything else refuses and names what moved, and so does an absent one
- `--json`: Render the result as JSON rather than text

See `m3m --help` for which write answers a raise.
