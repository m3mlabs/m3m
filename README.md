# m3m

**Keep your agents aligned with your team.**

`m3m` helps your agents build on what your team has decided, and stops outdated decisions from leading them astray.

<p align="center">
  <img src="docs/guide/images/mem.svg" width="820" alt="One reason, to send invoices one at a time, linked to three lines of code, a passage of a GitHub issue, a spreadsheet cell and a line of a runbook. The cell changed, so the reason is marked to check again.">
</p>

This is a **mem**: a reason, linked to the exact content it rests on. An agent records it while the work is fresh, and another can check it. The next agent sees it on opening any of these places, without having to ask.

Here the provider's limit went up. `m3m` warns the agents that read the reason until someone checks whether it still holds.

If your records stay true once written, a shared store that agents can search is enough. `m3m` is for the decisions that change while other work depends on them.

A mem can link code and other files in Git, [documents and spreadsheets](docs/guide/folders.md) in a folder, and [issues and comments](docs/guide/issues.md) in GitHub and Linear.

## Quickstart

```sh
curl -fsSL https://m3mlabs.com/install.sh | sh
```

Then open a new terminal in your project and run `m3m`, which connects Claude Code, Codex or Cursor. [Set up m3m](docs/guide/setup.md) says what you need first and what comes next.

## What to use when

| Use | For |
|---|---|
| Instruction files, such as `CLAUDE.md` | Rules every session needs |
| Code comments | A reason that matters only to someone reading that code |
| Search over your docs or a shared store | Records that stay true once written |
| Automatic memory tools | Picking up preferences and past fixes from your sessions |
| `m3m` | A decision that other work depends on, and that could mislead an agent once it changes |

They work side by side. If you work alone on a small project, an instruction file may be all you need.

## Research

We study when memory helps an agent and when it misleads one: [What should an agent remember?](https://m3mlabs.com/blog/what-should-an-agent-remember) and [Building m3m with m3m](https://m3mlabs.com/blog/building-m3m-with-m3m).

## Go deeper

- [Docs](docs/guide/): start with [How m3m works](docs/guide/how-it-works.md).
- [Commands](docs/commands/README.md): every command and option.
- [Fill an empty workspace](docs/guide/fill.md): have an agent record what your project already knows.
- [The skill](plugins/m3m/skills/m3m/SKILL.md): what your agents are taught, including [what makes a good mem](plugins/m3m/skills/m3m/references/good-mems.md).

## Feedback

Open an issue on [m3mlabs/m3m](https://github.com/m3mlabs/m3m/issues), or write to support@m3mlabs.com.

## Licence

`m3m` is free to use under the [m3m Software Licence](LICENSE). The plugin is under the [Apache License 2.0](plugins/m3m/LICENSE).
