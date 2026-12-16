# Standing instructions

A standing instruction tells your agent when to record a reason.

When you set up a project, `m3m` offers to add one to `CLAUDE.md` or `AGENTS.md`. To add it later, run:

```sh
m3m setup --agent-instructions
```

Change its wording as you like. Set-up won't overwrite it.

## What makes a good reason

A good reason passes four tests:

1. **It is about the content**, not about the file or issue that holds it.
2. **It can be checked** against what each selection says now.
3. **It adds something** the content doesn't say: a cause, a consequence or a limit.
4. **It says what to check** when the content changes.

"Implements issue #212" fails. This passes: "Sends one invoice at a time, because the provider drops same-customer requests within a second. If the provider lifts that rule, check whether these can run in parallel."

## Add your team's rules

Put your own rules in the same file, such as:

```markdown
- Before you finish, link the code that meets an
  acceptance criterion to that criterion's lines.
- Before a merge, have a second agent check the
  branch's mems.
- If a mem rests on a person's decision, ask them
  before you change it.
```
