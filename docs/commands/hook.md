<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m hook

Install the commit hook in this repository, and run the hooks that ship inside `m3m`. Changes no mem

```text
m3m hook [OPTIONS] <COMMAND>
```

## Commands

- [`install`](#m3m-hook-install): Have Git report, before each commit, the mems the staged content orphans or drifts
- [`uninstall`](#m3m-hook-uninstall): Remove the commit hook: the whole `hook.m3m` section
- [`pre-commit`](#m3m-hook-pre-commit): What Git runs before a commit: the report `install` wires in
- [`read`](#m3m-hook-read): Surface mems after recognized reads, edits and Git handoffs
- [`session-start`](#m3m-hook-session-start): What an agent harness's hook runs when a session starts or compacts

## Options

- `--json`: Render the result as JSON rather than text

## m3m hook install

Have Git report, before each commit, the mems the staged content orphans or drifts.

Sets `hook.m3m.event` and `hook.m3m.command` in this repository's own Git configuration, which every linked checkout of it shares, so one install covers them all. Nothing is committed and no tracked file changes. It runs alongside the hook directory's own `pre-commit`, which runs last. Any other key under `hook.m3m`, such as `hook.m3m.enabled`, is kept. On a Git that would not run the hook, this refuses before it writes anything. It warns, and still installs, when `m3m` is not on `PATH`.

```text
m3m hook install [OPTIONS]
```

### Options

- `--json`: Render the result as JSON rather than text

## m3m hook uninstall

Remove the commit hook: the whole `hook.m3m` section.

Removes the section from this repository's own Git configuration, every key in it, including any that `install` did not write, such as `hook.m3m.enabled`. A repository without it is left as it is.

```text
m3m hook uninstall [OPTIONS]
```

### Options

- `--json`: Render the result as JSON rather than text

## m3m hook pre-commit

What Git runs before a commit: the report `install` wires in.

Prints to standard error, and only when the staged content orphans an endpoint or drifts a mem, or when its 10-second clock stops it before the drift answers. Exits 0 whether it prints or not.

```text
m3m hook pre-commit
```

## m3m hook read

Surface mems after recognized reads, edits and Git handoffs.

Reads a tool event from standard input. Reports relevant mems on supported reads and detected changes, and outstanding branch work after a recognized handoff or cleanup. Under `--harness cursor`, it prints one JSON line. Other harnesses ignore Cursor events.

```text
m3m hook read [OPTIONS]
```

### Options

- `--reset`: Clear what this session was already told, as a session start does
- `--harness <HARNESS>`: The harness whose hook runs this, which sets the event's shape and the answer's. Each lookup the hook runs is recorded under it, whatever `M3M_HARNESS` says

  [default: claude-code] [possible values: claude-code, codex, cursor]

## m3m hook session-start

What an agent harness's hook runs when a session starts or compacts.

Reads the event from standard input, pulls a replica first, and prints a line for each that applies: on a branch, the proposals and raises its review holds; on mainline, the unlanded branches no worktree here has checked out; anywhere, even outside a checkout, the open drift and the remote endpoints no read could check; after any other line, a pull that failed. A completed check ends with update instructions when notices are on and the service has a newer release. Prints nothing without a store. Under `--harness cursor`, it prints the lines as one JSON line; under another harness, it prints nothing for a Cursor event.

```text
m3m hook session-start [OPTIONS]
```

### Options

- `--harness <HARNESS>`: The harness whose hook runs this, which sets the event's shape and the answer's. Each call the hook runs is recorded under it, whatever `M3M_HARNESS` says

  [default: claude-code] [possible values: claude-code, codex, cursor]
