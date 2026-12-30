# Documents and spreadsheets

m3m also works in a folder that isn't in Git. Run it at the top of the folder:

```sh
cd ~/Documents/retention
m3m
```

Answer `y` when it asks whether to use m3m there. Always start your agent in that same folder, not in one below it.

If this machine has several workspaces, run `M3M_WORKSPACE=<name> m3m` instead, and [name it again](workspaces.md#more-than-one) each time you start your agent. The workspace must be private: a public one takes nothing from a folder.

## Link a cell to a paragraph

Ask your agent to record the reason, or link the two yourself:

```sh
m3m link 'schedule.xlsx#Config!A2:B2' \
  'policy.docx#Data retention' \
  --reason "Purges after 30 days, because the policy \
says so. If the policy changes, change B2 before the \
next purge."
```

| To select                     | Write                          |
| ----------------------------- | ------------------------------ |
| Cells on the sheet `Config`   | `'schedule.xlsx#Config!A2:B2'` |
| The section under a heading   | `'policy.docx#Data retention'` |
| The paragraph that holds text | `'policy.docx#"We keep"'`      |
| Lines of a text file          | `notes.txt:12-14`              |

m3m compares a formula's text, not its result, so select the cells it reads too.

A mem is a recorded reason. A folder has no branches, so only a [maintainer](roles.md) can record in one, and everyone in your workspace gets a new mem at once. To check the mems there, run `m3m review --all`.

When you share the folder, include its hidden `.m3m-folder` file. Without it, a copy has no mems.
