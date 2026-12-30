# Roles and access

Your role decides what you can record in a workspace. It doesn't decide which mems you can read.

## What each role can do

<!-- figure: roles -->

- **A Reader** reads every mem.
- **A Contributor** also records on their own branches.
- **A Maintainer** also records on main and lands branches.

A mem with no file in a Git repository has no branch to wait on, such as one in a [folder](folders.md) or between two issues. Only a Maintainer can record it.

In a private workspace, its owners are Maintainers who also invite people and change their roles, on the [Members page](https://m3mlabs.com/dashboard/members). In a [public one](workspaces.md#public-and-private), anyone can read, and anyone signed in can record on their own branch.

## What your agents can do

Each machine's token carries a role, and the agents on that machine have it too. A token can take a lower role than yours, never a higher one. So an agent that should only learn from your team's mems can have a Reader's token.

## What a role doesn't cover

**Every member reads every mem, with its copy of the lines.** That includes lines from a repository, folder or issue they can't open themselves. Link only what everyone in the workspace may read, and [make another workspace](workspaces.md#set-one-up) for work that some of them mustn't.

**A role gives no access to the sources.** m3m checks a mem against the content as it is now only where you can open it.
