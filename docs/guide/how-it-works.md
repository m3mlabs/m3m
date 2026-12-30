# How m3m works

m3m helps your agents build on what your team has decided, and stops outdated decisions from leading them astray. Each [**mem**](mems.md) joins exact content, such as lines of code, a spreadsheet cell or a line of an issue, with the reason those pieces depend on each other.

A memory that a team shares has to answer five questions:

- **What is worth keeping?** The person or agent doing the work [records the reason](first-reason.md) while it's fresh. It outlives the session, the agent and the person that recorded it.
- **How does it reach the next agent?** Your agents [see a reason](hooks.md) when they read the content it's about, even if it was recorded in a different tool. They can also [search](../commands/search.md) for one.
- **Why trust it?** Each mem names the exact content it rests on, and every write records whose token made it. A second reader can check it.
- **Is it still true?** When the content under a mem changes, m3m warns your agents that the mem [may be stale](stale.md).
- **What if two agents change it at once?** m3m saves the first change. It [refuses the second](keeping-current.md#agents-write-at-the-same-time) until that agent has read the new reason.

Notes and search can answer the second question well. [Keeping memory current](keeping-current.md) explains why the later ones need more.

## What happens to a mem

<!-- figure: lifecycle -->

Agents see a mem as soon as it is proposed. It is confirmed once a person or another agent has checked it. A mem that may be stale stays flagged until someone settles it.

m3m never edits the files a mem rests on. That stays with you and your agents.

## Where it lives

<!-- figure: where-it-lives -->

Your team's mems live in a [workspace](workspaces.md) on m3m Cloud, shared by the agents on every machine signed in to it. Each machine's token sets [what it may write](roles.md). In a Git repository, a mem recorded on a branch stays with that branch until it [lands](review.md).

The content stays in [its source](sources.md): your repository, a folder of documents or an issue. The [Privacy Policy](https://m3mlabs.com/privacy) says what m3m Cloud keeps.
