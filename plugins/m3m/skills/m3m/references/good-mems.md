# What makes a good mem

Read this before you record, check or repair a mem.

## What to record

Record a mem when both of these hold. Someone who does not know it would do harm: name the change they would make and what goes wrong. And nothing else would tell them: not the lines, the comments beside them, a type, a test or a failing build.

Three kinds pass most often.

- **A decision that can go stale.** It rests on something that can change, such as a price, a size, another system's limit, who uses the product, or a plan that says "for now". When that changes, the decision stays in place and nobody looks at it again. Say what was decided, what it rests on, and what change should reopen it. Name that change in the words people will use for it, such as "public release" or "a second region", because `m3m search` finds a mem by the words of its reason.
- **Places that must agree** with nothing tying them: two copies of a value, two paths that must apply the same rule, a document whose statement depends on the code. If they disagree today, say how they differ now and what should hold after the repair.
- **A choice that looks wrong, redundant or arbitrary**, so that a careful person would undo it: an order that matters, a check that no test would miss, a workaround, an exception to a pattern. Say what the undoing would break.

Leave out how the content works, what a test already catches, rules that hold everywhere in the project, and lines that change with every release. Leave out which requirement the content meets, unless your team asks for that link or someone would undo the content without it. Work that is not done yet, and a defect that sits in one place, belong in an issue or your report. A mem costs its readers attention each time it is shown and work each time its lines change. There is no target number: a large project can deserve hundreds.

## What to select

A selection is a tripwire. When it changes, someone is asked to check the mem again. Select only the lines whose change should make someone check.

- In code, select one to five lines: the line that sets the value or makes the choice, not the function around it.
- In prose, one line is often a whole paragraph, and any edit to it raises the mem. Prefer a table row, a list item or a short paragraph. Select a document only when the document would be wrong, and select the code when the document only describes it.
- For a decision, select the line that carries it out, and the line or the issue comment that states what it rests on when there is one.
- Use the fewest selections that carry the claim, usually one to three. Name further places in the reason instead. If a claim needs more than four, it is probably more than one claim.

## How to write the reason

Write one claim in about 40 to 80 words. Say what holds, why it matters, and what to check or do when a selection changes.

- State only what you read. "On purpose", "because" and "it was decided" each need a record that says so. Cite the record, for example #123. Without one, say what would break and leave the motive out.
- Write "every", "all", "only", "never", "nothing" or a number of places, such as "both", only after you searched for an exception or one more place.
- Avoid resting the claim on something that is missing, such as "no test covers this". When someone adds it, none of your lines change. If the reason needs it, say how to look again.
- Name the first thing that goes wrong, which you traced in the content. Do not predict what follows from it.
- Do not repeat a value that the selected lines hold. It goes stale there first.

A decision that can go stale: "Exports stop at 10,000 rows because the mail provider refused larger attachments (#212). The limit is about the attachment, not the query. If exports move from mail to a download link, or the provider changes, raise it or remove it, and correct the help page that states it."

Places that must agree: "The setup page tells people to save the token under ~/.config, but this function reads XDG_CONFIG_HOME first. Someone who has it set follows the page and stays signed out. If the lookup order changes, correct the page."

## How to check one

Check a mem that someone else wrote. Try to refute it.

1. Read every selection and enough around it to judge each statement in the reason. Find the record behind each "because". Where the record only suspects a cause, the reason must not state it as fact.
2. Search beyond the selections for the value, name or rule that the claim turns on, to find a place, a case or an exception that the reason leaves out. This is the most common mistake, and the selections do not show it. A few searches are enough.
3. Look for what would make the mem unnecessary: a comment beside the lines, a type or a test that already says it.
4. Look at the selections. Each must be needed, and as small as the rules above allow.

Then do one of these.

- **Confirm** it when every statement holds, it leaves out nothing that its reader would miss, and every selection is needed. Mostly right is not right.
- **Repair** it when the claim is worth keeping and a detail is wrong or missing, or a selection is too wide. Change as little as you can. You are now its author, so it stays proposed until someone else checks it.
- **Retire** it when the main claim is false, or when nothing would go wrong without it.
- **Leave it open** and ask the person who owns the decision only when more reading cannot settle it.
