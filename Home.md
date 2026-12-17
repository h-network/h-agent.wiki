**Use Claude Code, Codex, agy and Grok Build from one command line.** Open your preferred assistant, ask one question from a script, or let another assistant pick up a conversation without pasting the whole transcript.

[Install and sign in](https://github.com/h-network/h-agent/wiki/Install-and-launch) · [Share a conversation](https://github.com/h-network/h-agent/wiki/Sessions-and-context) · [Connect a local model](https://github.com/h-network/h-agent/wiki/Local-inference) · [Build an app](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK)

## Try it in a project

Use a trusted directory. The standard installer sets up all four CLIs, seeds vendor settings and grants project trust to that directory. If you already manage your CLIs, see the [launcher-only install](https://github.com/h-network/h-agent/wiki/Install-and-launch#keep-your-existing-setup).

```bash
curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/main/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
h-agent --help
```

**Direct launches and `run` skip approval prompts by default.** The next command leaves approvals to the vendor for this shell. Check your vendor settings too, especially on a shared machine.

```bash
export AGENT_SKIP_PERMISSIONS=0
h-agent claude
```

Sign in if prompted. You are now in Claude Code's own interface. After you exit, try `h-agent codex`, `h-agent agy` or `h-agent grok` to open a different one.

## Hand a task to another assistant

In a trusted Git repository, sign in to the CLIs you want to use. These commands each print one answer and return you to the shell.

```bash
h-agent run claude --session checkout \
  "Checkout allows 20 requests per minute per customer. Summarize the rule."
h-agent run codex --session checkout "Which boundary cases should we test?"
h-agent run grok --session checkout --history-turns 2 \
  "Turn the rule and tests into a short PR checklist."
```

You gave the limit only to Claude. Look for Codex to suggest testing requests 20 and 21 and Grok to include them in its checklist. The shared name `checkout` carries the conversation. You can also use one CLI throughout. Omit `--session` for a fresh question. [Choose exactly how much history to share](https://github.com/h-network/h-agent/wiki/Sessions-and-context).

## Watch a handoff

The video uses a fictional routing incident as one example. Watch how the amount of shared context changes as the assistant changes.

[![Terminal walkthrough of three assistants sharing selected context](https://raw.githubusercontent.com/h-network/h-agent/develop/assets/demo/walkthrough.gif)](https://github.com/h-network/h-agent/raw/refs/heads/develop/assets/demo/poc.mp4)

[Watch with sound](https://github.com/h-network/h-agent/raw/refs/heads/develop/assets/demo/poc.mp4) · [Read the transcript](https://github.com/h-network/h-agent/blob/develop/examples/terminal/README.md#transcript)

## What lean defaults save

A CLI sends tool descriptions along with your prompt. By default, h-agent keeps shell access and trims optional tools. Lean runs used fewer tokens in **17 of 18** paired comparisons across code review and troubleshooting tasks.

| Local model | Total tokens saved | Tasks passed with full tools | Tasks passed with lean tools |
| --- | ---: | ---: | ---: |
| Qwen 35B | 45% | 5 of 9 | 7 of 9 |
| Qwen 8B | 61% | 3 of 9 | 2 of 9 |

Each setting had one attempt per CLI and task. Totals include unsuccessful attempts. The smaller model passed fewer tasks with lean tools, so check both cost and accuracy for your work. [See the measurements](https://github.com/h-network/h-agent/blob/develop/README.md#lean-by-default) or [choose a fuller toolset](https://github.com/h-network/h-agent/wiki/Accounts-and-profiles).

## Choose a guide

| I want to… | Start here |
| --- | --- |
| Install h-agent, sign in or reopen a native conversation | [Install and launch](https://github.com/h-network/h-agent/wiki/Install-and-launch) |
| Pass only recent answers to another CLI | [Sessions and context](https://github.com/h-network/h-agent/wiki/Sessions-and-context) |
| Separate a work login from review settings | [Accounts and profiles](https://github.com/h-network/h-agent/wiki/Accounts-and-profiles) |
| Compare CLIs on vLLM or Ollama | [Local inference](https://github.com/h-network/h-agent/wiki/Local-inference) |
| Connect an MCP server or inspect shell commands | [Tools and logs](https://github.com/h-network/h-agent/wiki/Tools-and-logs) |
| Stream events or supply history from another app | [Scripts and streaming](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming) |
| Submit HTTP jobs or build a browser client | [HTTP API and SDK](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK) |

**Which version?** The release installer uses [main](https://github.com/h-network/h-agent/tree/main). It includes the CLI, local sessions and the unversioned HTTP API. The [develop branch](https://github.com/h-network/h-agent/tree/develop) also includes REST v1, the TypeScript SDK and the browser demo. Pages mark those additions explicitly.
