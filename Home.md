**Use Claude Code, Codex, agy and Grok Build from one command line.** Open your preferred assistant, ask one question from a script, or let another assistant pick up a conversation without pasting the whole transcript.

## [Start the hands-on feature tour](https://github.com/h-network/h-agent/wiki/Feature-tour)

Tell Claude about a fictional router, ask Codex to change its OSPF area and check the result in Telegram. The tour starts with a fresh install and includes commands, expected results and cleanup. You can follow it with a single provider.

**Choose your version.** The [tour installer](https://github.com/h-network/h-agent/wiki/Feature-tour#install) selects `develop` for the installer and its downloads. The [release installer](https://github.com/h-network/h-agent/blob/main/README.md#install) selects `main`, an earlier launcher with fewer commands.

| I want to… | Try it on `develop` |
| --- | --- |
| Keep a conversation across providers | [Hand off a conversation](https://github.com/h-network/h-agent/wiki/Feature-tour#hand-off-a-conversation) |
| Write a script or supply my own history | [Stream the answer](https://github.com/h-network/h-agent/wiki/Feature-tour#stream-the-answer) · [Control recall](https://github.com/h-network/h-agent/wiki/Feature-tour#control-recall) |
| Build a client | [Try the API with curl](https://github.com/h-network/h-agent/wiki/Feature-tour#use-the-api) · [REST and SSE reference](https://github.com/h-network/h-agent/blob/develop/docs/serve.md) |
| Chat from a phone | [Pair a Telegram bot](https://github.com/h-network/h-agent/wiki/Feature-tour#continue-in-telegram) |
| Keep work and personal logins separate | [Switch accounts](https://github.com/h-network/h-agent/wiki/Feature-tour#switch-accounts) |
| Point a CLI at my own model | [Try local inference](https://github.com/h-network/h-agent/wiki/Feature-tour#try-local-inference) |
| Check whether a tool really ran | [Call an MCP tool](https://github.com/h-network/h-agent/wiki/Feature-tour#call-an-mcp-tool) · [Inspect command logs](https://github.com/h-network/h-agent/wiki/Feature-tour#inspect-command-logs) |

[Full command reference](https://github.com/h-network/h-agent/blob/develop/README.md#use) · [OpenAPI](https://github.com/h-network/h-agent/blob/develop/api/v1/openapi.yaml)

## Watch a handoff

The video and measurements below come from an earlier build. Use the [feature tour](https://github.com/h-network/h-agent/wiki/Feature-tour) for the current commands.

The video uses a fictional routing incident as one example. Watch how the amount of shared context changes as the assistant changes.

[![Terminal walkthrough of three assistants sharing selected context](https://raw.githubusercontent.com/h-network/h-agent/22e623061977b1de2eeb56810ff92e53eab3deb9/assets/demo/walkthrough.gif)](https://github.com/h-network/h-agent/raw/22e623061977b1de2eeb56810ff92e53eab3deb9/assets/demo/poc.mp4)

[Watch with sound](https://github.com/h-network/h-agent/raw/22e623061977b1de2eeb56810ff92e53eab3deb9/assets/demo/poc.mp4) · [Read the transcript](https://github.com/h-network/h-agent/blob/22e623061977b1de2eeb56810ff92e53eab3deb9/examples/terminal/README.md#transcript)

## Earlier benchmark results

The benchmark compared a full toolset with a smaller one that kept shell access. Lean runs used fewer tokens in **17 of 18** paired comparisons across code review and troubleshooting tasks.

| Local model | Total tokens saved | Tasks passed with full tools | Tasks passed with lean tools |
| --- | ---: | ---: | ---: |
| Qwen 35B | 45% | 5 of 9 | 7 of 9 |
| Qwen 8B | 61% | 3 of 9 | 2 of 9 |

Each setting had one attempt per CLI and task. Totals include unsuccessful attempts. The smaller model passed fewer tasks with lean tools, so check both cost and accuracy for your work. [See the measurements](https://github.com/h-network/h-agent/blob/22e623061977b1de2eeb56810ff92e53eab3deb9/benchmarks/results/README.md).
