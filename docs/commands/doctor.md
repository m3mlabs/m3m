<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m doctor

Check that this `m3m` works in this repository: the `m3m` on `PATH`, Git, the commit hook, the plugin in Claude Code, Codex, and Cursor, the Linear key, the GitHub token, and the workspace. Writes nothing, and exits 3 when a check fails. In a marked folder, skips Git and the commit hook.

Shows the install method and update notice setting. When notices are on, shows the last stable release seen from this workspace's service without contacting it. If it is newer, shows how to update this install. Set `M3M_UPDATE=off` or put the word `off` in `update` beside `credentials.env` to stop recording releases. Builds without a source commit stamp leave notices off.

```text
m3m doctor [OPTIONS]
```

## Options

- `--json`: Render the result as JSON rather than text
