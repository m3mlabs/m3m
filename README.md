# m3m

**Institutional memory for your agents and swarms.** Memory they don't have to ask for.

A person carries yesterday into today. An agent starts every session from zero. It either works out again what the last agent learned, or never finds out there was anything to learn: the decision made three sessions ago, the constraint another agent discovered, the document that has to change when this function does. Search finds what an agent asks for. `m3m` works alongside it, and brings up what the agent didn't know to look for.

`m3m` gives a team of agents one memory:

- **Captured at the source.** The person or agent doing the work records what it learned while the reason is fresh. Another person or agent can check it independently.
- **Recalled unasked.** The memory finds the next agent at the moment it touches the work, automatically, similar to how a human's memory works.
- **Kept true.** A memory that may be stale is flagged for every agent, until someone settles it.

## How it compares

|  | Markdown files | Code comments | Graphify | Graphiti | m3m |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Recorded by the agent doing the work | ✓ | ✓ | ✗ | ✗ | ✓ |
| 2. Holds the why that the content doesn't say | ✓ | ✓ | ◐ | ◐ | ✓ |
| 3. Recalled when the agent reads the content | ◐ | ◐ | ◐ | ✗ | ◐ |
| 4. Recalled when the agent edits the content | ✗ | ◐ | ✗ | ✗ | ✓ |
| 5. Connects code, docs and issues | ◐ | ✗ | ◐ | ◐ | ◐ |
| 6. Flags what a change makes stale | ✗ | ✗ | ✗ | ◐ | ✓ |
| 7. Supports independent confirmation | ✗ | ✗ | ✗ | ✗ | ✓ |

✓ yes · ◐ partly · ✗ no

What each ◐ means:

- **2. Holds the why**
  - Graphify: only what docstrings, comments such as `# WHY:` and `# NOTE:`, and design documents in the source already say.
  - Graphiti: only what the conversations it ingests state.
- **3. Recalled on read**
  - Markdown files: only the file the harness loads is read in full. The files it points to, and the right section of each, are read only if the agent opens them.
  - Code comments, m3m: only for the lines the agent reads.
  - Graphify: a hook steers searches toward the graph, but the agent still has to run a query.
- **4. Recalled on edit**
  - Code comments: only if the comment falls within the lines the agent viewed before editing.
- **5. Connects code, docs and issues**
  - Markdown files: the prose names files and issues, but nothing links to them in a way a tool can follow.
  - Graphify: local files and URLs it can fetch, with no issue-tracker connector.
  - Graphiti: only what your own code ingests.
  - m3m: only the sources it reads today: Git files, [files in a folder](docs/guide/folders.md) that is no repository, GitHub issues, pull requests and comments, and Linear issues and comments.
- **6. Flags what a change makes stale**
  - Graphiti: a fact is marked invalid only when a newer message contradicts it.

## Example

**Week 1.** An agent builds the nightly invoice sync. The accounting provider silently drops two requests for the same customer that arrive within one second. The team learned this the hard way and wrote it down in issue #212. So the agent sends invoices one at a time, adds a test for the ordering, and notes it in the on-call runbook. Then it records why:

```console
$ m3m link src/sync.rs:41-58 'github:acme/ledger#212:14-16' \
    --reason "Sends one invoice at a time. The provider drops same-customer requests within a second, so parallel sends lose invoices."
m-c40180 proposed token=94079647.369397fe.47e70d1a
```

That is a **mem**: a reason attached to the exact lines it rests on. The agent also links the test and the runbook to the same lines of the issue. A reviewing agent checks each reason against both selections and confirms it.

**Week 6.** A different agent, in a new session, is asked to make the sync faster. It takes 40 minutes, and the code is plainly serial. Parallelizing it is the obvious fix. The tests would pass, because the mock provider drops nothing. Invoices would start to vanish in production.

The agent never searches for issue #212. It has no reason to. But opening the file shows that lines 41-58 rest on #212, and why:

```text
m3m: 1 mem in src/sync.rs
41-58 with github:acme/ledger#212:14-16 (confirmed)
  Sends one invoice at a time. The provider drops same-customer requests within a second, so parallel sends lose invoices.
```

So it parallelizes across customers and stays serial within each one. The sync takes four minutes, and no invoice is lost. It updates the reason to match, and a reviewer confirms it again.

**Week 12.** The provider ships idempotency keys, and someone edits the decision in #212: the one-second rule is gone. Nobody remembers everything that was built around it. `m3m` does:

```console
$ m3m drift 'github:acme/ledger#212'
3 raised in 1 group
3 drifted on one side

[1] github:acme/ledger#212:14-16 drifted (confirmed)
  diff
  @@ -14,3 +14,3 @@
   ## Decision
  -Never send two requests for one customer within a second of each other: the provider drops the second.
  +The provider deduplicates by idempotency key since June 2, so requests for one customer may overlap.
   Owner: billing team.
  docs/runbook.md
    m-37c162 88-93 token=f2ccb845.d51df91f.47e7cb34
      Tells on-call never to replay a customer's invoices in bulk, because of the one-second rule.
  src/sync.rs
    m-c40180 41-58 token=e8cd23c3.3693c37e.47e7cb34
      Parallel across customers, serial within one. The provider drops same-customer requests within a second.
  tests/sync_order.rs
    m-850359 12-30 token=50e188f3.fc94c98d.47e7cb34
      Asserts per-customer ordering, which the provider's one-second rule requires.

nothing raised outside the named targets
```

The next agent removes the restriction from the code, the test and the runbook together, not only from the file it happened to open.

A code comment might have saved week 6. Only a mem saves week 12.

## Quickstart

```sh
curl -fsSL https://m3mlabs.com/install.sh | sh
```

Then open a new terminal in your project and run `m3m`, which connects Claude Code, Codex or Cursor. [Set up m3m](docs/guide/setup.md) says what you need first and what comes next.

## Go deeper

- [Docs](docs/guide/): start with [How m3m works](docs/guide/how-it-works.md).
- [Commands](docs/commands/README.md): every command and option.
- [The skill](plugins/m3m/skills/m3m/SKILL.md): what your agents are taught, including what makes a reason useful.

## Feedback

Open an issue on [m3mlabs/m3m](https://github.com/m3mlabs/m3m/issues), or write to support@m3mlabs.com.

## Licence

`m3m` is free to use under the [m3m Software Licence](LICENSE). The plugin is under the [Apache License 2.0](plugins/m3m/LICENSE).
