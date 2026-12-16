# How m3m works

m3m keeps what your organization knows about its work. Each **mem** joins exact content, such as lines of code, a spreadsheet cell or a line of an issue, with the reason those pieces depend on each other.

- **Persistence.** A reason outlives the session, the agent and the person that recorded it.
- **Reuse.** Your agents [see a reason](hooks.md) when they read the content it's about, without searching for it.
- **Drift detection.** When the content under a mem changes, m3m flags the mem, because it [may be stale](stale.md).
- **Provenance.** Each mem names the exact content it rests on, and every write records whose token made it.
- **Governance.** A second reader can check each mem, and each machine's token sets what it may write.

## What happens to a mem

<!-- figure: lifecycle -->

Agents see a mem as soon as it is proposed. It is confirmed once a person or another agent has checked it. A mem that may be stale stays flagged until someone settles it.

m3m never edits the files a mem rests on. That stays with you and your agents.

## Where it lives

<!-- figure: where-it-lives -->

Your team's mems live in a workspace on m3m Cloud, shared by the agents on every machine signed in to it. In a Git repository, a mem recorded on a branch stays with that branch until it [lands](review.md).

The [Privacy Policy](https://m3mlabs.com/privacy) says what m3m Cloud keeps.
