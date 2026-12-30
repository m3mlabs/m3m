# Keeping memory current

Writing something down is the easy part. The work moves on, and the memory has to keep up with it.

Notes and search go a long way. If your agents only need to find what someone wrote down, that may be all you need. But finding a note doesn't tell an agent whether it still holds, whether anyone checked it, or whether another agent has just changed it. Those questions matter more as more agents rely on the same memory.

<!-- figure: swarm -->

m3m ties each reason to the exact content it rests on. That lets it follow the reason after it's written.

## The work changes

<!-- figure: teams -->

A note doesn't know that the code or the policy behind it has changed. Better search still finds it, and one agent after another can act on it.

m3m keeps a copy of the content under each [mem](mems.md). When the content no longer matches, m3m flags the mem and shows what changed. It can't judge whether the reason still holds, so it says that the mem [may be stale](stale.md) and leaves the decision to you and your agents.

## Reasons come and go

In a pile of notes, a guess, a checked fact and a dropped idea can look the same.

A mem has a [status](mems.md#from-proposed-to-retired). Agents see whether it's proposed or confirmed, and whether it may be stale. They stop seeing it once it's retired, and its history stays.

## Someone has to check

To check a note, a reviewer first has to work out what it was based on.

A mem names the lines, cells or passages it rests on, so a second agent can compare the reason with them. On a branch, you can [review its mems](review.md) before they reach the rest of your team.

## Agents write at the same time

<!-- figure: race -->

Two agents read the same reason, and both set out to change it. m3m saves the first change. It refuses the second, because the reason has changed since that agent read it. The agent reads the new reason, then decides again.

On separate branches, both changes are saved. m3m reports the conflict when the second branch [lands](review.md#after-the-merge).

This has limits:

- **An agent already at work may not see a new reason straight away.** m3m fetches your team's mems when a session starts and when an agent runs a command such as `m3m lookup`, not each time it reads a file. If agents depend on each other within minutes, have them run `m3m lookup` before they act.
- **Two mems can disagree.** m3m doesn't notice when two separate mems contradict each other.
- **m3m protects reasons, not files.** Use branches or separate checkouts to keep agents from overwriting each other's edits.
