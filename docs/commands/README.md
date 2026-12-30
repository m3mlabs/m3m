<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m

Keep the reasons behind your work, and show each one to the next agent that reads the lines it is about.

Run `m3m` yourself, in a project, to set up this machine and the project. Your agent runs the rest. For questions about m3m, see https://m3mlabs.com/llms.txt.

```text
m3m [OPTIONS] <COMMAND>
```

## Commands

- [`mcp`](mcp.md): Serve mem tools over MCP on standard input and output
- [`init`](init.md): Name the workspace this clone uses, join one with a token, or mark a folder
- [`login`](login.md): Join a workspace through a browser, and use it in this repository
- [`sync`](sync.md): Ask the outcome of this replica's writes that await one, then pull its log from the shared service, and print the position it reached
- [`lookup`](lookup.md): Return mems whose span lies in a selection: a file, a Linear field or its `https://linear.app/` link, a GitHub body or its `https://github.com/` link, or a range of the lines of one of them
- [`search`](search.md): Find mems by the words of their reasons and of their files' paths, the best match first
- [`link`](link.md): Register a mem on one selection or more, up to eight
- [`update`](update.md): Advance or restate a mem, and settle a moved endpoint's path. Never sets `confirmed`: a confirmed mem whose assertion this changes returns to `proposed`
- [`confirm`](confirm.md): Ratify a mem as stated and set its tier to `confirmed`
- [`retire`](retire.md): Withdraw a mem and keep its history
- [`drift`](drift.md): Report mems where an endpoint changed after the basis or moved
- [`status`](status.md): Report the standing of the store in four sections, and a fifth on mainline, writing nothing
- [`review`](review.md): Report what a change asks a reviewer to answer, in counted sections, writing nothing
- [`show`](show.md): Read one mem: its row, who registered, confirmed, and retired it, the update or land that last changed it, its reason, and where each endpoint stands in the selected snapshot
- [`view`](view.md): Write one page that shows the workspace's mems, and open it in a browser
- [`land`](land.md): Promote a branch's states to the global scope, and report each conflict: a state whose base revision is no longer the global revision, or whose global state is retired, stays on the branch, except a retirement that names no successor, written after mainline retired the mem, which leaves it and keeps mainline's retirement. Runs from any checkout; exits 3 on a conflict. A branch with no states lands nothing and succeeds, and a name that is no local or remote-tracking branch and holds no states is refused
- [`discard`](discard.md): Remove a branch's states, leaving the global state as it is. Runs from any checkout. A branch with no states removes nothing and succeeds, and an unknown name is refused as `land` refuses it
- [`report`](report.md): Record a problem with `m3m`, a defect or work it cost: what you ran, what `m3m` did, and what you expected, for a reader without your transcript. `m3m report list` prints every entry, and `m3m report export` prints the entries you select for sharing
- [`usage`](usage.md): Read the usage records: one per `m3m` invocation, with what ran, how it ended, how long it took, and what recorded it. Changes no mem
- [`hook`](hook.md): Install the commit hook in this repository, and run the hooks that ship inside `m3m`. Changes no mem
- [`doctor`](doctor.md): Check that this `m3m` works in this repository: the `m3m` on `PATH`, Git, the commit hook, the plugin in Claude Code, Codex, and Cursor, the Linear key, the GitHub token, and the workspace. Writes nothing, and exits 3 when a check fails. In a marked folder, skips Git and the commit hook
- [`setup`](setup.md): Connect agents to this repository or marked folder

## Options

- `--json`: Render the result as JSON rather than text
- `-V, --version`: Print version

Answer a raise:

| The raise shows | Answer | Command |
| --- | --- | --- |
| The relationship holds, with content unchanged, changed, narrowed, or re-found, and you may ratify | Re-vouch at `confirmed` | `m3m confirm` |
| The same, but you wrote the change, the content is uncommitted on a branch, or the reason needs restating | Re-vouch at `proposed` | `m3m update` with `--keep-reason` or `--reason` |
| An endpoint moved or renamed, with the same content | Re-vouch the address | `m3m confirm` or `m3m update` |
| A broken endpoint whose passage you find elsewhere, or whose candidate you adopt | Succeed | `m3m link --replaces` with `--keep-reason` or `--reason` |
| A relationship that ended | Retire | `m3m retire` |
| Evidence that cannot decide, or a decision a person owns | Leave it open | No write |

`m3m confirm` ratifies the mem as it stands. Use `m3m update` when you cannot or should not ratify. An `update` that takes new content needs `--keep-reason` or `--reason`, even with no stored reason. Every write except an `m3m link` without `--replaces` takes `--expect` with the token from the row that listed it. That token accepts the address and the extent the row showed, so read a moved, narrowed, or re-found span where it stands now before you write.
