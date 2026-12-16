<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m report

Record a problem with `m3m`, a defect or work it cost: what you ran, what `m3m` did, and what you expected, for a reader without your transcript. `m3m report list` prints every entry, and `m3m report export` prints the entries you select for sharing.

An entry changes no mem and stands in no scope, so it is recorded from any checkout, a detached head included. It keeps no category.

```text
m3m report [OPTIONS] <TEXT>
m3m report <COMMAND>
```

## Commands

- [`list`](#m3m-report-list): Print every report entry, in the order written
- [`export`](#m3m-report-export): Print the selected entries as versioned JSON for you to review and share. Uploads nothing and changes no entry

## Arguments

- `<TEXT>`: What happened, in your own words

## Options

- `--json`: Render the result as JSON rather than text
- `--on <ID|COMMAND>`: The mem identifier, or a unique prefix with at least six hex digits, or the `m3m` command the entry concerns

## m3m report list

Print every report entry, in the order written

```text
m3m report list [OPTIONS]
```

### Options

- `--json`: Render the result as JSON rather than text

## m3m report export

Print the selected entries as versioned JSON for you to review and share. Uploads nothing and changes no entry.

Each entry keeps its time, text, the command `--on` named, and what recorded it: the versions, origin, and harness. It leaves out the session, the checkout, its branch and head, and a mem `--on` named. The text is exported as written and is not anonymized, so read every entry before you share it.

```text
m3m report export [OPTIONS] <--ids <SEQ,...>|--from <SEQ>>
```

### Options

- `--ids <SEQ,...>`: The sequence numbers to export, separated by commas. A number no record holds refuses the export
- `--json`: Render the result as JSON rather than text
- `--from <SEQ>`: The first sequence number of an inclusive range. Needs `--to`
- `--to <SEQ>`: The last sequence number of the range. A range may hold no record
