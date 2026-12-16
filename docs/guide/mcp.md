# Connect another agent

[Set up m3m](setup.md) first, which connects Claude Code, Codex and Cursor. Any other agent connects in one of these two ways.

It won't see reasons by itself, so tell it to look up a file before it edits it.

## Connect over MCP

Add this to your agent's MCP settings, then restart it:

```json
{
  "mcpServers": {
    "m3m": {
      "type": "stdio",
      "command": "m3m",
      "args": ["mcp"]
    }
  }
}
```

## Run the commands

If you wrote the agent yourself, have it run this when it reads a file, and add the reasons to its context:

```sh
m3m lookup <file> --json
```
