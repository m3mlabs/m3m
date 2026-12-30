# Set up m3m

You need Git and [an account](https://m3mlabs.com/sign-in) first. For Cursor, you also need [its CLI](https://cursor.com/cli), `cursor-agent`. Invited, in a public repository, or outside Git? See [Other starts](#other-starts).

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

It signs you in through your browser, and asks which workspace this project should use. A workspace is where people store, read and share memories. You can create one there, or join your team's. [Learn more about workspaces](workspaces.md).

Then `m3m` asks which agents to connect. You sign in once on each machine, so in your next project, `m3m` starts with the workspace.

## 3. Restart your agent

Quit your agent, start it again in the project, and accept its trust prompt. Then [let it run m3m](permissions.md).

If your workspace is new, your agent can [fill it with what your project already knows](fill.md).

## Other starts

| You have | Do this |
| --- | --- |
| An invitation | Open its link and join, then follow the steps. |
| A second team or client, or a personal project | Follow the steps, and choose [another workspace](workspaces.md#more-than-one). |
| A public repository you maintain | Follow the steps to keep its memories private, or [make them public](public.md). |
| A clone with a `.m3m.json` | Follow the steps to read its memories, with no account. To record too, [sign in](public.md#record-in-it). |
| Documents in a folder | Install Git, on a Mac with `xcode-select --install`. Then follow the steps at the top of the [folder](folders.md). |
| A new repository with no remote | [Add the remote](workspaces.md#new-repositories-and-forks) before you record. |
