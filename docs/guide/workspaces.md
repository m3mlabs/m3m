# Workspaces

A workspace is where people store, read and share memories, called [**mems**](mems.md). Each mem is a recorded reason on the lines it's about.

What each person can do there depends on their [role](roles.md). Anyone can read a [public](#public-and-private) one.

## Set one up

1. [Create a workspace](https://m3mlabs.com/workspaces/new) and give it a name. You can also do this when [`m3m` signs you in](setup.md#2-run-it-in-your-project).
2. [Install m3m](setup.md), then run `m3m` in each project that should use the workspace.
3. Invite people on its [Members page](https://m3mlabs.com/dashboard/members), and send them the link it shows. They join, then do the same in their own clones.

Make a workspace for your team, and another for any work that some of them mustn't read, such as another client's.

## More than one

Projects that the same people may read, now and later, can share a workspace. To use another one in a project that hasn't chosen yet, run `m3m` and answer **Another workspace**. On the page that opens, you join, create or choose one.

In a project that has chosen, or that has a `.m3m.json`, run this instead:

```sh
m3m init --workspace <name>
```

If this machine hasn't joined that workspace yet, first run `m3m login` in a folder outside any repository, and join, create or choose it on the page. What you recorded before stays in the first workspace, where its members can still read it.

A project that never chose, and has no `.m3m.json`, uses the only workspace on your machine. Once the machine has joined a second one, that project shows no mems until you run `m3m` in it.

A [folder outside Git](folders.md) can't keep an answer. With several workspaces on your machine, name one each time you start your agent there:

```sh
M3M_WORKSPACE=<name> claude
```

Don't set it for your whole shell, because it overrides every project's answer.

## Sources

A mem links content where it already lives, such as code in Git or an issue in Linear. Your workspace keeps the reason and a copy of the lines it links. [Sources](sources.md) lists what a mem can link and what m3m keeps.

## Roles

Each member is a Reader, a Contributor or a Maintainer. The role decides what they can record. Every member reads every mem. [Roles and access](roles.md) has the details.

## Public and private

A private workspace is for your team. A public one is the memory of a public repository on GitHub.

|                                 | Private                         | Public                                           |
| ------------------------------- | ------------------------------- | ------------------------------------------------ |
| Who joins                       | People an owner invites         | Anyone who can push to its repository            |
| Who reads                       | Its members                     | Anyone, with no account                          |
| Who records on main             | Maintainers                     | Its members                                      |
| Who records on their own branch | Contributors and Maintainers    | Anyone signed in                                 |
| Mems link                       | Any repository, folder or issue | Only its repository's committed files and issues |

You choose when you create a workspace, and it can't change afterwards.

### Public repositories

To make a public workspace, or to record in one, see [Public repositories](public.md).

## New repositories and forks

m3m knows a repository by the address of its remote `origin`, or of [the one you name](#forks). A path on this machine doesn't count. Reasons recorded under one address don't show under another. The HTTPS and SSH addresses of one repository count as the same.

Give a new repository its remote before you record anything:

```sh
git remote add origin <url>
```

Reasons recorded before that stop showing once you add it, on your machine too. The same happens after the repository is renamed or moves to another host.

### Forks

If `origin` is your fork, which you send changes from, name the remote of the project itself, such as `upstream`, before you record anything:

```sh
git config m3m.remote upstream
```

A fork that your team maintains is a project of its own, so leave it as it is.

## CI

Create a token on your workspace's [Tokens page](https://m3mlabs.com/dashboard/tokens), and run the line it gives you.
