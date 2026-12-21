# Set up m3m

You need Git and [an account](https://m3mlabs.com/sign-in) first.

## 1. Install

<!-- choose -->

**macOS**

For Apple silicon.

```sh
curl -fsSL https://m3mlabs.com/install.sh | sh
```

**Linux**

For ARM64 and x86-64.

```sh
curl -fsSL https://m3mlabs.com/install.sh | sh
```

<!-- /choose -->

## 2. Run it in your project

Open a new terminal in your project and run:

```sh
m3m
```

It signs you in through your browser, then asks which agents to connect.

You sign in once on each machine, not for each project. In your next project, `m3m` only asks about agents. In two workspaces? [Choose one for each project](more-workspaces.md).

## 3. Restart your agent

Quit your agent, start it again in the project, and accept its trust prompt. Then [let it run m3m](permissions.md).
