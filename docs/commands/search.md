<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m search

Find mems by the words of their reasons and of their files' paths, the best match first.

Search while you plan, before you know which files matter. A mem matches where it holds any of the words, and one that holds more of them, or rarer ones, tends to come first. `refunds` also finds `refunded`, but `wrote` does not find `write`. Common words, such as `the`, do not count. A word such as `src/price.rs` matches as a whole.

The search covers every live mem this checkout sees, those on other repositories' files included. It does not search the documents, code or issues that mems rest on. Each mem comes with its reason and where its sides stand now, `drifted` where one has changed. `m3m show <id>` prints what changed.

```text
m3m search [OPTIONS] <WORD>...
```

## Arguments

- `<WORD>...`: The words to look for, apart or in quotes. After `--`, a word can begin with a dash

## Options

- `--json`: Render the result as JSON rather than text
- `--limit <N>`: How many mems to print

  [default: 10]
