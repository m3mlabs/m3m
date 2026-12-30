# Mems

A mem is a recorded reason, linked to the exact content it rests on.

<!-- figure: mem -->

This one says why invoices go out one at a time, and it rests on content in four places. The provider's limit has since gone up, so m3m marks the mem to be checked again.

## What's in one

- **A reason.** It says what the content alone doesn't, and what to check if that content changes. See [what makes a good one](instructions.md#what-makes-a-good-reason).
- **One to eight selections.** Each is an exact piece of a [source](sources.md), such as the lines of code, the issue's lines, the spreadsheet cell and the runbook's line above.
- **A copy of each selection**, which is how m3m notices a change.
- **A history.** It says who recorded the mem, who confirmed it and what changed it last.

Your agent [sees the reason](hooks.md) when it reads any of those places. To see everything in one mem, run `m3m show <id>`.

## From proposed to retired

| Status        | What it means                                                                         |
| ------------- | ------------------------------------------------------------------------------------- |
| **Proposed**  | Someone recorded it, and nobody has confirmed it as it stands. Agents see it already. |
| **Confirmed** | Someone checked the reason against its content and confirmed it.                      |
| **Retired**   | It no longer applies. Agents stop seeing it, and its history stays.                   |

A proposed or confirmed mem **may be stale** once its content changes. It stays flagged until the content is put back, or someone [keeps, restates or retires it](stale.md). A mem that was kept or restated is proposed again, until someone confirms it against the new content.

m3m doesn't stop an agent from confirming its own mem. To be sure of a second opinion, [have another agent check it](review.md).

## Who sees one

A mem recorded on a branch stays with that branch until it [lands](review.md#after-the-merge). Then every agent working from your main branch can see it. A mem that links no file in the repository, such as one between two issues, reaches the whole workspace at once.

[Roles and access](roles.md) says who can record and read them.
