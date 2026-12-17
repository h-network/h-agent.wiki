[Home](https://github.com/h-network/h-agent/wiki) / Tools and logs

## Start with the tools you need

The default lean toolset reduces the amount of tool documentation sent to the model. The exact tools depend on the CLI and model. Shell access alone can modify files or run programs. Use a trusted workspace and check the vendor's approval and sandbox settings.

| CLI | Lean behavior |
| --- | --- |
| Claude Code | Starts with Bash and disables slash commands. |
| Codex | Trims optional tools, skill discovery and delegation. Available shell and patch tools vary by model. |
| agy | Uses a managed `h-lean` agent with `run_command`. agy can add `manage_task` and MCP support. |
| Grok Build | Turns off subagents, memory, web search and planning. The headless tool allowlist applies to one-shot calls. |

For a different toolset, define a [named profile](https://github.com/h-network/h-agent/wiki/Accounts-and-profiles#define-reusable-settings). On Claude you can also choose built-ins for a single call.

```bash
AGENT_CLAUDE_TOOLS="Bash Read" h-agent claude
AGENT_CLAUDE_TOOLS=none h-agent run claude \
  "Rewrite this sentence more simply. The build concluded successfully."
```

`none` disables Claude built-ins. An empty value leaves the built-in selection to Claude. Native hooks and external integrations may still run. [Check the per-CLI limitations](https://github.com/h-network/h-agent/blob/main/docs/run.md#lean-defaults).

## Connect an MCP server

The shared Model Context Protocol registry lives at `~/.config/h-agent/mcp.json` and requires `jq`. Replace the example address and token path with your own trusted server. Only register servers you intend the selected CLIs to use.

```bash
h-agent mcp add docs --url https://docs.example.org/mcp --token-file "$HOME/.config/docs/token"
h-agent mcp list
h-agent claude mcp list
```

The first list shows h-agent's registry. The second asks Claude for its native list. h-agent reads the HTTP token at launch. For a local process, use `h-agent mcp add NAME -- COMMAND ARGS…`.

- **Claude and Codex** accept per-run selections. A profile can set `"mcp_servers": ["docs"]` or an empty list.
- **agy and Grok** can persist registrations. They reject explicit profile server lists. Check their native configuration when changing accounts or removing a server.

Use `AGENT_MCP=0 h-agent codex` to skip injection for a launch. Existing native registrations may still apply. To remove an entry, run `h-agent mcp remove docs` and remove any persistent copies with the vendor's own MCP command. [Read the selection rules](https://github.com/h-network/h-agent/blob/main/docs/accounts-and-profiles.md#select-mcp-servers).

## Review shell activity

```bash
AGENT_NAME=reviewer h-agent claude
h-agent --log reviewer
h-agent --log claude
h-agent --log
```

Capture is on by default. You can filter by label, CLI or native session ID prefix. A capture entry records session events or shell commands with metadata. The [named session transcript](https://github.com/h-network/h-agent/wiki/Sessions-and-context) separately stores questions and final answers.

- The log defaults to `~/.local/state/h-agent/commands.jsonl`. Set `AGENT_CAPTURE_FILE` to choose another path or `AGENT_CAPTURE=0` to disable capture.
- Commands can contain secrets. Treat the plaintext log as sensitive even though the file is created with mode `0600`.
- If the log is empty, confirm the CLI actually ran a shell command. Claude and Codex receive inline hooks. Check hook installation for agy and Grok, particularly if you skipped config seeding. The global agy hook can also capture native launches outside h-agent.

[Capture behavior by vendor](https://github.com/h-network/h-agent/blob/main/README.md#command-capture)
