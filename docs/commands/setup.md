<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m setup

Set up one or more harnesses for this repository or marked folder.

With terminal stdin and stderr, choose harnesses from a checklist on stderr. Use --harness to select them without a terminal. JSON output stays on stdout. Checks all selected harnesses and the released plugin before applying settings. Runs directly without confirmation, then reports remaining steps and doctor checks.

```text
m3m setup [OPTIONS]
```

## Options

- `--harness <HARNESS>`: Select harnesses with a comma-separated list. Setup runs Claude Code, Codex, then Cursor

  [possible values: claude-code, codex, cursor]
- `--json`: Render the result as JSON rather than text
- `--agent-instructions`: Add or preserve m3m's standing instruction in root AGENTS.md and CLAUDE.md files
