# Record your first reason

Pick a decision the next agent would miss, and tell your agent why you made it:

> In `src/sync.rs`, we send one invoice at a time, because the provider drops same-customer requests within a second. Record that with m3m.

Start a new session, and ask it to read the file:

> Read `src/sync.rs`. Why does it send one invoice at a time?

m3m adds a note like this to what the agent reads:

```text
m3m: 1 mem in src/sync.rs
2-3 (proposed)
  Sends one invoice at a time, because the provider
  drops same-customer requests within a second. If the
  provider lifts that rule, check whether these can run
  in parallel.
```

`proposed` means that nobody else has checked the reason yet. Agents see it either way.

No note? See [No reason showed up](troubleshooting.md#no-reason-showed-up). To have agents record reasons without being asked, give them a [standing instruction](instructions.md). To record what the whole project already knows, [fill the workspace](fill.md).
