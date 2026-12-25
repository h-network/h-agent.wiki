[Home](https://github.com/h-network/h-agent/wiki) / MCP tools and logs

## Start with the tools you need

Use a disposable workspace. Even one shell tool can modify files. Check the [launcher and vendor settings](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#permissions) before you run anything.

For a verifiable tool call, use the [local marker exercise](https://github.com/h-network/h-agent/wiki/Feature-tour#call-an-mcp-tool). It generates a fresh value on your own machine. Compare that value with the assistant’s answer. A server name in the registry only proves that the entry exists.

## Connect an MCP server

For an HTTPS server you trust, replace the example URL and supply its bearer through the exported variable `DOCS_TOKEN`. The command saves the variable name. The launcher needs the value at run time.

```bash
h-agent mcp add docs --url https://docs.example.org/mcp --token-env DOCS_TOKEN
h-agent mcp list
```

A missing or empty token causes the launcher to skip that entry. Treat registry output as private. It can include arguments, URLs and token references.

| Control | Effect |
| --- | --- |
| `AGENT_MCP=0` | Skip h-agent registry injection for this launch. Native and project registrations can remain available. |
| `"cloud_mcp": true` in a profile | Allow the CLI’s own managed connector discovery. |
| `h-agent mcp remove docs` | Remove the registry entry. Grok can keep a native copy. |

Claude and Codex receive entries for a single launch. Grok persists missing entries. Inspect the same account before removing a native copy with `h-agent grok mcp remove --scope user docs`. agy manages MCP itself.

## Review shell activity

```bash
AGENT_NAME=reviewer h-agent claude
```

After exiting the CLI, run `h-agent --log reviewer`. To filter by provider, run `h-agent --log claude`. Configured hooks record shell commands and session events. Commands may contain secrets. The log is plaintext at `~/.local/state/h-agent/commands.jsonl` by default.

Use `AGENT_CAPTURE=0` to skip automatic capture wiring. With Codex, enabling capture bypasses trust checks for all enabled hooks, even when `AGENT_SKIP_PERMISSIONS=0`. Verify hook behavior for your CLI before relying on the log.

[Registry details](https://github.com/h-network/h-agent/blob/develop/docs/tools.md#mcp-servers) · [Capture by CLI](https://github.com/h-network/h-agent/blob/develop/docs/tools.md#command-capture)
