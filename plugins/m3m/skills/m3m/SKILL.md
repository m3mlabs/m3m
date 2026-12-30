---
name: m3m
description: Use when planning work or gathering context for it, when work relies on a decision, constraint or consequence its content leaves unexplained, when a read or edit surfaces an m3m mem, when reviewing what still holds, or when a person asks about m3m itself or asks to fill an empty store. Applies to documents, spreadsheets, research notes, code and supported issue content.
---

# m3m

A mem records a claim about one or more selections of content. Its reason explains what a future reader needs to know and what to check when the content changes. Use the CLI or the local MCP tools available in your session. Each MCP tool takes an absolute `cwd` in the workspace you intend to use.

For saved files, work in a Git checkout or a folder marked with `m3m init --folder`. Folder-only mems are global in the selected store and can be checked as soon as a file is saved. For branch scope, range review, or finishing Git work, read the [Git branch guide](references/git.md).

When a person asks to fill a new or nearly empty store, follow [how to fill a store](references/bootstrap.md).

## Read what is known

While you plan, before you know which files matter, run `m3m search <words>` (`m3m_search`) with words from the task. It finds mems by the words of their reasons and of their files' paths, best match first. Read the content a result rests on before you rely on it, and look up its selections to find the other mems there. A search covers mems alone, so search the documents, code and issues as you otherwise would. No match means that no reason or path you can read holds those words, not that no decision was made.

Read the reason before acting. The selections have no direction. The reason tells you how they relate. With agent hooks installed, recognized reads bring mems into context. A count line says how many of a file's mems a read did not show. Read the lines you work on or run `m3m lookup <selection>` (`m3m_lookup`) to get their reasons. Use explicit lookup before editing unfamiliar content or when the tool you read through supplies no mems. `m3m show <id>` gives all the selections.

A `proposed` mem is its author's assertion and already participates in recall and drift. A `confirmed` mem was checked against the content as it stood then. An empty lookup means nothing is recorded there. A source marked `unavailable` could not be checked. A report's `not checked:` line identifies coverage gaps. Retry when the source is accessible or name the gap to the person relying on the result.

## Record a reason and what to check if the content changes

Record a mem while you still know why the work depends on it. Before your first one, read [what makes a good mem](references/good-mems.md): what is worth recording, what to select and how to write the reason.

Select the smallest passages, cells or lines that support the reason. One selection can carry a constraint. Up to eight can support a single claim. Give independently checkable claims separate mems. When a decision was made in conversation, select a record of the decision that a future reader can inspect.

```sh
m3m link <selection> [<selection>...] --reason "..."
```

A useful reason passes four tests:

- It makes a claim about the content, not about the reference or the file that holds it.
- A later actor can check it against the current content of each selection.
- It adds what the content alone does not say: a cause, a consequence, or a limit.
- It says what a later actor should check or do when the content changes.

For example, select a forecast policy passage and the cells showing one deal's signature status, rollout date and forecast status. A reason a future reader can act on is “This signed deal is excluded because its rollout date is blank and the policy requires a date. If a date is entered, check whether the deal now qualifies. If the policy changes, reapply its inclusion rule to this row.”

Use `m3m lookup` to preview a selection. For a supported issue or comment, take line numbers from that lookup. If `m3m link` shortens a selection, check that it kept the passage your reason depends on. `m3m link --help` and the `m3m_link` schema list the forms for files, workbook cells, document passages and issue content.

## Resolve a change

A changed selection raises the mem for inspection. A hook can surface it, or you can run `m3m drift --all` (`m3m_drift` with `all=true`). Start with the check the author left in the reason. Compare every part of the assertion with each current selection. A wording edit may leave the claim intact. A changed rule may call for revisiting the work that used it.

- If the reason still holds, record the current content as its basis with `m3m update <id> --expect <token> --keep-reason`.
- If the explanation changed, use `m3m update` with `--reason "..."`. Include what to check the next time. A restated claim returns to `proposed`.
- If a selection now points to the wrong passage, choose and inspect the successor. Use `m3m link --replaces` with the new selections, the reason and the predecessor's token. A suggested match can be a copy or a wider passage.
- If the relationship ended, use `m3m retire <id> --expect <token>`. Retirement keeps the history. Register a new mem if the relationship later returns.
- If the evidence is unavailable or the decision belongs to someone else, leave the mem open and say what would resolve it.

Take `--expect` from the row you inspected, and on the main branch commit the edit before the write. If a guarded write refuses because the content or mem moved, read it again before deciding. The answer table in `m3m --help` and the MCP server instructions gives the exact write for each case.

## Confirm a mem independently

By default, the author leaves a new, restated or replacement assertion proposed. A person or another agent can check it independently using `m3m show <id>`. Read every selection, then search beyond them for what the reason leaves out, as [how to check one](references/good-mems.md#how-to-check-one) says. If the whole reason holds, including the suggested response to a change, and leaves out nothing its reader would miss, run `m3m confirm <id> --expect <token>`. If it needs repair, follow **Resolve a change**. Teams choose who checks and when. The store accepts a confirmation from any session.

These writes change the mem store. Follow the permissions for the work, including during review. If a write is unavailable, report the mem and what the evidence supports.

When a person asks about m3m itself, such as who can read a mem or how to add a teammate, run `curl -fsSL https://m3mlabs.com/llms.txt`. Answer from it and the pages it links to, never from memory or a web tool's summary. If your sandbox blocks it, ask the person to allow it.

For setup or source access problems, run `m3m doctor`. If m3m fails, misleads, or wastes work, use `m3m report "..."` to record what you ran, what it did, and what you expected. Omit project content and PII. Inspect `m3m report export` before sharing it.
