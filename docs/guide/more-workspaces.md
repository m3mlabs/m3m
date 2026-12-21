# More than one workspace

With one workspace, every project on your machine uses it. Once you join a second, tell each project which one is its own.

## Join another workspace

In a project that belongs to it, run:

```sh
m3m login
```

Choose the workspace on the page that opens. This project now uses it.

In each project that uses your first workspace, run this once. Until you do, `m3m` there only lists the names to choose from, and your agent sees no reasons:

```sh
m3m init --workspace <name>
```

In a [folder outside Git](folders.md), neither command chooses. Set `M3M_WORKSPACE=<name>` where you start your agent.

## Public repositories

Where a repository's memory is public, you read it without signing in. To record in it, run `m3m login` once in a clone.

Anyone can then read your mems and the lines they're on, even before you push them.

## Forks

If `origin` is your fork, name the remote of the project itself, such as `upstream`, before you record anything:

```sh
git config m3m.remote upstream
```

## CI

Create a token on your workspace's [Tokens page](https://m3mlabs.com/dashboard/tokens), and run the line it gives you.
