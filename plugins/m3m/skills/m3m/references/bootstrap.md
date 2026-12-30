# Fill a store from what the project already knows

Survey the project, record mems, and have a fresh agent check each one. You plan the work, and the agents you start do the reading. The [`m3m` skill](../SKILL.md) gives the commands.

## 1. Agree what to read

- **Files** are always read.
- **History** is the commits, issues, pull requests and reviews you can reach. Use it when it is there.
- **Agent sessions** are the transcripts that agents keep on this machine. They can hold private text. Read them only after the person says yes to a message that names the folder, says that the text goes to the model you run on, and says who can read the mems that come from it: everyone in the workspace, and anyone at all if the workspace is public. `m3m status` marks a public one `(public)` only where it can tell, so name both unless you know.

Take the scope the person gave, or the whole project. In a Git repository, start from an up-to-date main branch with no uncommitted changes. Run `m3m status` to see that the store answers.

If the store already holds mems, first have the proposed ones checked, as section 3 says. Then start with the files that nobody read. The last report names them, if the person still has it. Otherwise run `m3m lookup <file>` on each file, and start with those that hold no mems. Have the agents you start look up a file's mems before they add one to it.

## 2. Find

Divide the whole scope into areas of about equal work, by what belongs together, with documents beside the code they describe. Leave out generated files, vendored code, translations and fixtures. Start a fresh agent for every area in the same round, so that all of the scope is covered once before any part gets a second look. A project of a few hundred files usually needs five to ten:

> Read the `m3m` skill and its guide `references/good-mems.md`. Your area is <area>. Search the history for its paths and topics, and its files for limits, defaults, promises, workarounds and odd choices, and open the parts that matter. Record as `proposed` the 20 to 30 findings that would cost the most if someone missed them, and stop there. Put independent searches and reads in one turn, and record several mems in one turn. Another agent checks each mem after you, so never confirm your own. If another agent's mem says the same as yours, leave both, because that agent may be about to retire its own. Reply with the identifiers, the pairs that say the same, the files you did not get to, the places that disagree today, and the questions that only a person can settle.

Start one more agent for the decisions, because the lines that carry one out do not say when it has gone stale:

> Read the `m3m` skill and its guide `references/good-mems.md`. List what is true of this project today and could change without anyone editing the lines that depend on it: its stage, who uses it and how many, who can see it, where it runs, what it costs, its suppliers and their limits, its plans and prices, its names and addresses, and everything called temporary, planned, deferred or "for now". The README, the plans, the design documents and the latest records say most of it. Then find the decisions that rest on each, in whatever file they are, and record them as `proposed`, with the event that should reopen each. Reply as the other agents do, and add the list.

If the person allowed agent sessions, start one more agent for them:

> Read the `m3m` skill and its guide `references/good-mems.md`. The sessions are in <folder>. Search what people wrote there for decisions, corrections and explanations about <scope>, such as "instead", "don't", "because", "for now" and "it turned out", and read around each match. A later session beats an earlier one, and the files beat both. Keep what still holds and what neither the files nor the history say. Select the lines that carry it out, and write a reason that a reader can judge without the session: say what would break, and leave out a motive that only the session gives. Never record a secret, or anything about a person. Record up to 30 as `proposed`, and never confirm your own. Reply as the other agents do, and give the session and the line behind each mem.

If the person set a limit on cost or time, start the agent for the decisions and half of the areas first, and let what they took, their checks included, decide how many more to start. Leave an area unread rather than a mem unchecked: the next run can pick up an area.

## 3. Check

As soon as an area is finished, give its mems to a fresh agent, about 40 at a time. Have those from sessions checked before you finish, because a later run cannot tell which session is behind one. Do not use a weaker model for the check than for the finding. Pass on the identifiers and where the history or the session behind each is, and nothing else that the first agent said:

> Read the `m3m` skill and its guide `references/good-mems.md`. You did not write these mems, and some are wrong: <identifiers>. Check each one as "How to check one" says, with `m3m show <id>`, and confirm, repair, retire or leave it. If one says the same as a mem that is not on this list, retire neither. Reply with the identifiers under each outcome, the pairs that say the same, and one line on each repair, retirement and open question.

A repaired mem has a new author, so collect the repaired ones and give them to another fresh agent. If one needs a second repair, have it cut down to the statements that held both times, and checked once more.

Settle the duplicates yourself once no other agent is at work. Read the pairs that the agents named, and the duplicate groups that `m3m status --max-rows all` lists. A group shares its selections, but its mems can make different claims. Retire a mem only when the one you keep says all that it says.

When every mem is checked and there is room for more, start another round on the files that nobody got to and the areas that gave the most.

## 4. Report

Tell the person how many mems were confirmed, repaired and retired, and which remain open. List the places that disagree today first, because each is a likely defect. Then list the questions that only they can settle, and what was retired, with a few words on why. End with the sources and files that nobody read, and ask the person to keep the report, so that a later run can start there.
