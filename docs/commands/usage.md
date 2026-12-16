<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m usage

Read the usage records: one per `m3m` invocation, with what ran, how it ended, how long it took, and what recorded it. Changes no mem

```text
m3m usage [OPTIONS] <COMMAND>
```

## Commands

- [`list`](#m3m-usage-list): Print the latest usage records, oldest first, with each record's sequence number, session, origin, command, exit status, duration, and output size. Prints no output text
- [`export`](#m3m-usage-export): Print the selected records as versioned JSON for you to review and share. Uploads nothing and changes no record

## Options

- `--json`: Render the result as JSON rather than text

## m3m usage list

Print the latest usage records, oldest first, with each record's sequence number, session, origin, command, exit status, duration, and output size. Prints no output text

```text
m3m usage list [OPTIONS]
```

### Options

- `--json`: Render the result as JSON rather than text
- `--limit <N>`: How many records to print [default: 100]
- `--before <SEQ>`: Print only records before this sequence number, to read an older page

## m3m usage export

Print the selected records as versioned JSON for you to review and share. Uploads nothing and changes no record.

Each record keeps its time, command, exit status, duration, output size, and what recorded it: the versions, origin, and harness. It leaves out the arguments, the output, the session, and the checkout.

```text
m3m usage export [OPTIONS] <--ids <SEQ,...>|--from <SEQ>>
```

### Options

- `--ids <SEQ,...>`: The sequence numbers to export, separated by commas. A number no record holds refuses the export
- `--json`: Render the result as JSON rather than text
- `--from <SEQ>`: The first sequence number of an inclusive range. Needs `--to`
- `--to <SEQ>`: The last sequence number of the range. A range may hold no record
