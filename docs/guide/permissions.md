# Let your agent run m3m

Your agent runs `m3m` commands to look up reasons and record new ones. Allow them once on each machine, in your own settings. In a file the project shares, they would apply to everyone.

## Claude Code

Add this to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(m3m lookup *)",
      "Bash(m3m search *)",
      "Bash(m3m status *)",
      "Bash(m3m drift *)",
      "Bash(m3m review *)",
      "Bash(m3m show *)",
      "Bash(m3m doctor *)",
      "Bash(m3m link *)",
      "Bash(m3m confirm *)",
      "Bash(m3m update *)",
      "Bash(m3m retire *)",
      "Bash(m3m report *)",
      "Bash(m3m sync *)"
    ]
  }
}
```

## Codex

In your project, start Codex, type `/hooks`, and trust m3m's hooks.

Codex also runs your agent's commands in a sandbox where `m3m` fails. To let `m3m` out, add this to `~/.codex/rules/default.rules` and restart Codex:

```python
prefix_rule(
    pattern = ["m3m", [
        "lookup", "search", "status", "drift", "review",
        "show", "doctor", "link", "confirm",
        "update", "retire", "report", "sync",
    ]],
    decision = "allow",
)
```

## Cursor

Cursor's sandbox stops `m3m` too. Add this to `~/.cursor/sandbox.json`, with your own home directory:

```json
{
  "additionalReadwritePaths": ["/home/you/.local/share/m3m"],
  "networkPolicy": {
    "allow": [
      "sync.m3mlabs.com",
      "api.github.com",
      "api.linear.app"
    ]
  }
}
```

Every command your agent runs can then reach that folder and those sites. Leave out GitHub or Linear if you don't link to it.

## Landing a branch

The lists for Claude Code and Codex leave out `m3m land` and `m3m discard`, which settle a whole branch. Add them if you want your agent to run those too.

Next, [record your first reason](first-reason.md).
