# Decisions in GitHub and Linear

When a decision is in an issue, link the lines that state it to the work that follows from it.

## Link the lines

Print the issue with its lines numbered:

```sh
m3m lookup https://github.com/acme/ledger/issues/212
```

Then add the line numbers to the end of the same address:

```sh
m3m link src/sync.rs:2-3 \
  'https://github.com/acme/ledger/issues/212:14-16' \
  --reason "Sends one invoice at a time, because \
the provider drops same-customer requests within a \
second. If the provider lifts that rule, check \
whether these can run in parallel."
```

The address of a pull request, a comment or a Linear issue works the same way. If someone edits those lines, m3m flags the mem, because it [may be stale](stale.md).

## Give m3m access

m3m reads issues as you, so set this up on each machine.

**GitHub:** sign in to the [GitHub CLI](https://cli.github.com) with `gh auth login`.

**Linear:** create a personal API key in Linear, under Settings → Security & access. Read access is enough. Then make a file that only you can read:

```sh
mkdir -p ~/.config/m3m
touch ~/.config/m3m/credentials.env
chmod 600 ~/.config/m3m/credentials.env
```

If you set `XDG_CONFIG_HOME`, make it in `$XDG_CONFIG_HOME/m3m` instead.

Open the file in an editor and add:

```text
M3M_LINEAR_API_KEY=<key>
```

With no GitHub CLI, add a `GITHUB_TOKEN=<token>` line to the same file.
