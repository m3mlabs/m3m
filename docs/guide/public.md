# Public repositories

A public workspace holds the memories of one public repository on GitHub. Anyone can read them, with no account. [Compare it with a private one](workspaces.md#public-and-private).

## Make one

You need to administer the repository.

1. [Create the workspace](https://m3mlabs.com/workspaces/new?kind=public). The page has you link GitHub and choose the repository.
2. Commit the `.m3m.json` that the workspace's home page shows, at the root of the repository.
3. [Set up m3m](setup.md) in your clone, and sign in as below.

Every clone that has the file now uses the public workspace, even if it used a private one before. Only a clone where you chose a private workspace keeps it. To use the public one there too, run:

```sh
git config --local --unset m3m.workspace
```

If the repository turns private, the workspace closes.

## Record in it

You read a public workspace without signing in. To record in it, run `m3m login` once in a clone.

Anyone can then read the reasons you record and the lines they're on, even before you push them. To keep yours private, name [another workspace](workspaces.md#more-than-one) in your clone first, with `m3m init --workspace <name>`.
