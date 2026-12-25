**Give Codex a change number. Ask Claude to recall it. Check what Grok actually received.**

[![Bash shows the same question twice. Adding --session ospf brings back CHG-418.](https://raw.githubusercontent.com/h-network/h-agent/develop/assets/demo/handoff.gif)](https://github.com/h-network/h-agent/blob/develop/assets/demo/handoff.mp4?raw=true)

[Watch the 2:16 walkthrough](https://github.com/h-network/h-agent/blob/develop/assets/demo/handoff.mp4?raw=true) · [Copy the commands](https://github.com/h-network/h-agent/blob/develop/docs/demo.md) · [Download the Bash replay](https://github.com/h-network/h-agent/blob/develop/assets/demo/handoff.cast?raw=true)

The walkthrough uses three real CLIs with the same local Qwen model. At **00:45**, the question stays the same and only the session flag changes. At **01:08**, open Grok’s transcript to see the quoted history. At **01:39**, continue in the browser.

## Try it yourself

| Start here | What you can check |
| --- | --- |
| [Install and sign in](https://github.com/h-network/h-agent/wiki/Install-and-launch) | Run one question with your preferred CLI. |
| [Hand off a conversation](https://github.com/h-network/h-agent/wiki/Sessions-and-context) | Inspect the saved exchange, change CLIs and fork from a specific turn. |
| [Run the full feature tour](https://github.com/h-network/h-agent/wiki/Feature-tour) | Follow a fictional router change through the terminal, API and chat clients. |
| [Use a local model](https://github.com/h-network/h-agent/wiki/Local-inference) | Probe your server, save a profile and check the route used by a real run. |
| [Choose a login or profile](https://github.com/h-network/h-agent/wiki/Accounts-and-profiles) | Change the account, model or effort independently of history. |
| [Stream a reply](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming) | Read progress as it arrives and save one final answer. |
| [Connect an app](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK) | Submit a job, recover its result, attach a file or pair a device. |
| [Verify an MCP call](https://github.com/h-network/h-agent/wiki/Tools-and-logs) | Compare a fresh tool result with a value recorded on your machine. |

These guides follow [develop](https://github.com/h-network/h-agent/tree/develop). For the released version, use [main](https://github.com/h-network/h-agent/tree/main). Agents run as your OS user. [Check permissions](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#permissions) before you start.
