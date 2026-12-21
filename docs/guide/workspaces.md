# Workspaces

A workspace holds your team's mems on m3m Cloud, shared by every machine signed in to it. In [more than one workspace](more-workspaces.md)? Choose one for each project.

## Sources

<!-- figure: sources -->

A mem links content where it already lives: code in Git, documents and spreadsheets in a [folder](folders.md), and [issues](issues.md) in GitHub and Linear. That content stays where it is, and m3m reads it on your machine, with your own access.

Your workspace keeps each mem's reason and a copy of the lines it links. The copy is how m3m notices change. When someone edits those lines, m3m compares them with the copy, flags the mem and shows you what changed. You then keep the mem, restate it or retire it, as [When a mem may be stale](stale.md) shows.

## Roles

<!-- figure: roles -->

Each member has a role, and each machine's token carries it. A Reader reads every mem. A Contributor also records on their own branches, and a Maintainer also records on main and lands branches. A machine's token can take a lower role than yours, never a higher one. In a private workspace, its owners are Maintainers who also invite people and change their roles.

A role decides what you can do in the workspace, not in the places its mems link. Every member reads every mem with its copy of the lines, even from a repository, folder or issue they can't open themselves, so link only what everyone in the workspace may read. m3m checks a mem against the lines as they are now only where you can open them.

## Public and private

A private workspace is for your team. A public one is the memory of a public repository on GitHub.

|                                 | Private                         | Public                                           |
| ------------------------------- | ------------------------------- | ------------------------------------------------ |
| Who joins                       | People an owner invites         | Anyone who can push to its repository            |
| Who reads                       | Its members                     | Anyone, with no account                          |
| Who records on main             | Maintainers                     | Its members                                      |
| Who records on their own branch | Contributors and Maintainers    | Anyone signed in                                 |
| Mems link                       | Any repository, folder or issue | Only its repository's committed files and issues |

A mem recorded on a branch stays with that branch until a Maintainer lands it on main.

You choose when you create a workspace, and it can't change afterwards. A public workspace's home page gives you a `.m3m.json` to commit, so every clone finds it. If its repository turns private, the workspace closes.
