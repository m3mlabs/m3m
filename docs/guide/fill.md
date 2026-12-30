# Fill an empty workspace

A new workspace has nothing to show your agents yet. Ask one to fill it with what your project already knows:

> Use m3m to fill our workspace from this project's files and history.

In Claude Code, you can also run `/m3m:bootstrap`.

Your agent starts other agents to read the project and record what a later change could break or leave out of date. A second agent then checks each reason against the content.

## What it reads

| Source | When |
| --- | --- |
| **Files** | Always |
| **History**: commits, issues, pull requests and reviews | When your agent can reach it |
| **Past agent sessions** on your machine | Only if you say yes |

Sessions can hold private text. It goes to the model your agent runs on, and everyone in the workspace can read the mems that come from it. In a [public workspace](public.md), that is anyone at all.

## Before you start

- **Switch to your main branch**, with nothing uncommitted. Mems recorded on another branch stay there until it [lands](review.md#after-the-merge).
- **Start small.** Reading a whole project takes many tokens. In our trials, 34 files cost $16 at Claude Opus prices, and about 340 files cost $47. Name one folder to see what you get:

> Use m3m to fill our workspace from `src/billing` and its history.

## What you get

Your agent reports what it recorded, and:

- **Places that disagree today**, such as a page that states an old limit. Each is a likely mistake.
- **Questions that only you can answer.**
- **What it retired, and why.**
- **What nobody read.** Keep the report, and ask again to go on from there.

[See the mems on one page](view.md). If one is wrong, tell your agent why, and it will correct or retire it.
