[Home](https://github.com/h-network/h-agent/wiki) / Sessions and context

## Try a handoff you can verify

[Watch the example](https://github.com/h-network/h-agent/blob/develop/assets/demo/handoff.mp4?raw=true) · [Use the local Qwen profile from the video](https://github.com/h-network/h-agent/blob/develop/docs/demo.md)

These commands assume you [signed in](https://github.com/h-network/h-agent/wiki/Install-and-launch#choose-a-cli) to Codex and Claude. Work in a trusted Git checkout. Run `h-agent session list` first. Choose a fresh name throughout if you already have an `ospf` conversation.

Give only Codex the change number, then read the file h-agent wrote.

```bash
h-agent run codex --session ospf "CHG-418 moves R1 from OSPF area 0 to 10. Just reply OK."
jq . ~/.h-agent/sessions/ospf.jsonl
```

Ask Claude the question once without history.

```bash
h-agent run claude "Did I give you a CHG number?"
```

Press **↑** in Bash. Add `--session ospf` and a space before the first quote. Leave the question unchanged.

```bash
h-agent run claude --session ospf "Did I give you a CHG number?"
jq -r '.prompt' ~/.h-agent/sessions/ospf.jsonl
```

After two successful saved turns, the file should contain the original change and one copy of the question. The standalone call stayed out of this session. To check the actual input forwarded to another CLI, [open Grok’s transcript](https://github.com/h-network/h-agent/blob/develop/docs/demo.md).

## Give one assistant a fresh view

```bash
h-agent run codex --session ospf --history-turns 0 --json "What is an OSPF area?" |
  jq '{history_turns_included, history_bytes_included, response}'
```

Expect zero prior turns and zero history bytes. A successful answer is still saved. Omit `--session` for a one-off run.

| Limit | Example | Default |
| --- | --- | --- |
| Complete exchanges | `--history-turns 5` | 3 |
| Age since completion | `--history-age 2h` | No cutoff |
| Rendered history size | `--history-bytes 16K` | 30 KiB |

h-agent selects the most recent complete pairs that fit and quotes them in chronological order. The current question stays outside the history budget. [Inspect history bytes and model input](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#measuring-a-headless-turn).

## Fork from an earlier turn

```bash
h-agent session fork ospf rollback --turn 1
jq . ~/.h-agent/sessions/rollback.jsonl
h-agent run codex --session rollback "How would I undo this change?"
```

Use an unused destination. The copy includes the first exchange. Further turns in `rollback` leave `ospf` untouched. You can also [fork by run ID](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#fork-a-saved-conversation).

## Find or forget a conversation

`h-agent session list` lists local names. Use `h-agent session forget rollback` only when you want to delete that local copy. Vendor histories and command logs have separate lifetimes.

**Session names span working directories, logins and launch profiles.** Saved text is plaintext. Each provider you select receives the recalled history. Use different names for projects that must stay separate.

## Choose where history lives

| How you work | Where to check |
| --- | --- |
| `h-agent run … --session ospf` | `~/.h-agent/sessions/ospf.jsonl` |
| `h-agent serve ospf` | The startup conversation uses that same file. Additional conversation IDs have their own [server scope](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#manage-transcripts). |
| `h-agent claude` | Claude’s native session, accessible through the commands below |
| [Structured stdin](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming#supply-history-from-your-application) | Your application supplies the history and saves the result. |

## Inspect an interactive session

After an interactive turn, run this from the same directory and account.

```bash
h-agent session info claude --json | jq
```

Copy the reported `session_id` into `h-agent session export claude UUID --json`, replacing `UUID`. Substitute `codex`, `grok` or `agy` for a different CLI. Check `observed_at`, `estimated` and any `reason` before using a reading. Missing values are unknown. [Native context](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#check-interactive-context) · [Dialogue export](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#export-interactive-dialogue)
