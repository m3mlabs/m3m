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
- **It shows no mems.** Nobody has recorded a reason on that file, or it's on a branch that hasn't [landed](review.md#after-the-merge).
- **It says `not checked`.** m3m couldn't read something a reason rests on, such as [an issue](issues.md). The line says why.

## You moved the project

If you use Cursor, run `m3m setup` there again.

## You deleted `.m3m-folder`

Restore it from the Trash or a backup. A new one starts with no reasons.

## macOS blocked m3m

Allow it in System Settings → Privacy & Security, then run it again.

## Update

1. Quit your agents, and [run the install command](setup.md#1-install) again.
2. Run `m3m setup` in each project.
3. Start your agents again. In Codex, trust the hooks again if it asks.

## Report a problem

Ask your agent to record the problem with `m3m report`, then to save the entry with `m3m report export`. Read the file, then attach it to an issue on [m3mlabs/m3m](https://github.com/m3mlabs/m3m/issues) or send it to support@m3mlabs.com.
