# Fix or update m3m

In the project, run:

```sh
m3m doctor
```

It prints a fix under each problem. Ignore a warning about something you don't use.

## No reason showed up

Look the file up yourself:

```sh
m3m lookup <file>
```

- **It shows a reason.** Your agent may have seen it earlier in the session, since each reason shows once. If not, restart the agent at the project's root and accept its trust prompt. In Codex, also [trust the hooks](permissions.md#codex).
- **It shows no mems.** A mem is a recorded reason. Nobody has recorded one on that file, or it's on a branch that hasn't [landed](review.md#after-the-merge).
- **It says `not checked`.** m3m couldn't read something a reason rests on, such as [an issue](issues.md). The line says why.

## A teammate sees nothing

Have them run `m3m doctor` in their clone, and compare it with yours:

- **It names another workspace, or none.** They join yours with an [invitation](https://m3mlabs.com/dashboard/members) from an owner, then [choose it](workspaces.md#more-than-one) in this project.
- **It names the same one.** Compare `git remote -v`. Reasons recorded under another address, such as a fork's, [don't show](workspaces.md#new-repositories-and-forks).
- **The address is the same too.** The reason may be on a branch that hasn't [landed](review.md#after-the-merge), so it shows only there. Or they don't have the lines it's about yet: push your commits, and have them pull.

## Recorded in the wrong workspace

You can't move a recorded reason to another workspace. What you can do in the wrong one depends on where the reason is:

- **On a branch that hasn't [landed](review.md#after-the-merge).** Run `m3m discard <branch>`. It drops every reason recorded on that branch, and no one can open them again.
- **On main, or in a folder.** In a checkout of main, or in that folder, run `m3m lookup <file>` for its identifier and token, then `m3m retire <id> --expect <token>`. It stops showing beside the file, but everyone who can read that workspace can still open it, with the lines it quotes.

Then [choose the right workspace](workspaces.md#more-than-one) for the project, and record the reason again.

## You moved the project

If you use Cursor, run `m3m setup` there again.

## You deleted `.m3m-folder`

Restore it from the Trash or a backup. A new one starts with no reasons.

## macOS blocked m3m

Allow it in System Settings → Privacy & Security, then run it again.

## Update

When your service runs a newer release, your agent can tell you at session start. You can also see the instructions in your terminal once a day for each new release, or any time with `m3m doctor`. You choose when to update.

1. Quit your agents.
2. In your own terminal, [run the install command](setup.md#1-install) again for the latest release.
3. Run `m3m setup` in each project.
4. Start your agents again. In Codex, trust the hooks again if it asks.

To turn off notices, set `M3M_UPDATE=off` or put the word `off` in a file named `update` beside `credentials.env`.

## Remove m3m

### From a project

- **Claude Code:** run `claude plugin uninstall m3m@m3m --scope local`.
- **Codex:** delete the `m3m@m3m` entry from the project's `.codex/config.toml`.
- **Cursor:** delete `.cursor/m3m`, `.cursor/skills/m3m` and m3m's entries in `.cursor/hooks.json`.

Then delete m3m's lines from `CLAUDE.md` and `AGENTS.md`. If you added the [commit hook](hooks.md#check-your-own-commits), run `m3m hook uninstall`. In a folder outside Git, delete `.m3m-folder` too, unless anyone may want its reasons again.

### From your machine

Remove m3m from your projects first, and take out the [permissions](permissions.md) you gave it. Revoke this machine's tokens, for every workspace, on [your account page](https://m3mlabs.com/account). Then run these, without the lines for an agent you don't use. The last one deletes the program, its copies of your mems, and its keys:

```sh
claude plugin marketplace remove m3m
codex plugin remove m3m@m3m
codex plugin marketplace remove m3m
rm -r ~/.local/bin/m3m ~/.local/share/m3m ~/.config/m3m
```

### From m3m Cloud

An owner deletes a workspace, with all its mems, at the foot of [its home page](https://m3mlabs.com/dashboard). You delete your account at the foot of [your account page](https://m3mlabs.com/account), which first lists the workspaces that go with it. Neither can be undone. What you recorded in a workspace you share stays there.

## Report a problem

Ask your agent to record the problem with `m3m report`, then to save the entry with `m3m report export`. Read the file, then attach it to an issue on [m3mlabs/m3m](https://github.com/m3mlabs/m3m/issues) or send it to support@m3mlabs.com.
