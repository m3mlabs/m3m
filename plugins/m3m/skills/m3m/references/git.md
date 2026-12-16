# Mems on a Git branch

## Scope

A mem with a file in the current repository stays on the branch that wrote it until its work lands. A mainline write is global at once. A detached head reads global state and refuses a write that requires a branch. A mem with no file in the repository, such as one between two issues, is global even when created on a branch. To answer a mem joining a repository file and a marked-folder file, work in a checkout of that repository.

## Review a range

From the branch under review, run:

```sh
m3m review <base>...HEAD
```

Use the branch the work started from as `<base>`, for example `origin/main`. Three dots compare from the merge base. Read the counted sections, the closing `other paths:` count of what lies outside the report, and any `not checked:` coverage gaps. `m3m review --help` explains the sections. Follow the closing command when the review requires those additional rows. Use `m3m show <id>` for a specific mem, including one that a handoff names.

Check the reasons that concern this change. A row marked `(unchanged since the base)` reads as it did before the change and can still matter if the change relies on it. Follow the main skill's independent confirmation and drift guidance. A retirement that names `replaced by <id>` is reviewed through the successor. If a retired relationship still holds, report it for registration again. If permissions prevent a repair, give the mem, evidence and proposed command. For line selections taken from the reviewed commit, include `--at <reviewed head>` in a suggested repair that supports it.

## Finish a branch

Once the work has merged, update local mainline and run `m3m land <branch>` to promote the branch’s mems. It works from any checkout, even after branch deletion. Verify the merge yourself before running it. On a conflict, follow the `next:` line. If the work was abandoned, `m3m discard <branch>` drops its branch state.
