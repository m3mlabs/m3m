# Sources

A source is where the content under a mem lives. It stays there, and one mem can link content from several sources.

<!-- figure: sources -->

## What a mem can link

| Source            | What you can select                                                      | How to                                      |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------------- |
| Files in Git      | Lines, a value in a JSON file, cells of a sheet, a passage of a document | [Record a reason](first-reason.md)          |
| Files in a folder | The same                                                                 | [Documents and spreadsheets](folders.md)    |
| GitHub            | Lines of an issue, a pull request or a comment                           | [Decisions in GitHub and Linear](issues.md) |
| Linear            | Lines of an issue or a comment                                           | [Decisions in GitHub and Linear](issues.md) |

A [public workspace](workspaces.md#public-and-private) links only its repository's committed files and issues.

## What m3m reads

m3m reads files and issues on your machine, with your own access.

m3m never edits a source. Changing the work stays with you and your agents.

## What your workspace keeps

Your workspace keeps each mem's reason and a copy of the lines it links, not your files.

The copy is how m3m notices change. When someone edits those lines, m3m compares them with the copy, flags the mem and shows you what changed. You then keep the mem, restate it or retire it, as [When a mem may be stale](stale.md) shows.

Everyone in the workspace can read these copies, even from a source they can't open themselves. [Roles and access](roles.md#what-a-role-doesnt-cover) says what to check before you link one.
