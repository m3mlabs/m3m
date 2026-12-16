<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m update

Advance or restate a mem, and settle a moved endpoint's path. Never sets `confirmed`: a confirmed mem whose assertion this changes returns to `proposed`

```text
m3m update [OPTIONS] [ID]
```

## Arguments

- `[ID]`: The mem identifier, or a unique prefix with at least six hex digits

## Options

- `--expect <TOKEN>`: The token of the row you read: the mem's revision, then a part for each side saying where it stood, each after a dot. A write that finds anything else refuses and names what moved, and so does an absent one
- `--json`: Render the result as JSON rather than text
- `--batch <FILE>`: Read a JSON array of independent updates from a file, or - for standard input. Each item needs id (an identifier or a unique prefix) and expect. Other update fields use snake_case and apply only to that item
- `--at <AT>`: The commit to resolve every endpoint from. Naming one re-vouches at that commit deliberately and lifts the mainline check that HEAD holds each basis. [default: the working tree]
- `--reason <REASON>`: Why the relationship holds, in your own words. Replaces the stored reason. A write that takes a new basis needs this or `--keep-reason`
- `--keep-reason`: Keep the stored reason, after checking each of its claims against each endpoint as this write reads it. A mem with no reason has none to keep, so a new basis for it needs `--reason`

See `m3m --help` for which write answers a raise.
