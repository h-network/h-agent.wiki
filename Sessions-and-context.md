[Home](https://github.com/h-network/h-agent/wiki) / Sessions and context

A named session lets you carry selected questions and answers from one CLI to another. Each call starts a new vendor process. h-agent reads the conversation from disk, chooses recent exchanges and sends them as quoted text ahead of the new question.

## Try a handoff you can verify

Run these commands from a trusted Git checkout with the chosen CLIs authenticated. You can substitute one CLI throughout.

```bash
h-agent run claude --session rollout \
  "Our release is named Juniper. Its rollback threshold is 2% errors. Acknowledge both facts."
h-agent run codex --session rollout \
  "What is the release name and when should we roll back?"
h-agent run agy --session rollout --history-turns 1 \
  "Turn those facts into a one-line alert."
```

Codex should be able to name Juniper and the 2% threshold. agy receives only the Codex question and answer. If that reply left out a detail, agy cannot recover it from the first exchange. Increase `--history-turns` to include it.

To check exactly how much history h-agent sent, inspect the final record with `jq`.

```bash
h-agent run grok --session rollout --history-turns 1 --json \
  "Suggest a title for this alert." |
  jq '{response, history_turns_included, history_truncated}'
```

The count measures complete earlier exchanges. A true `history_truncated` means h-agent omitted some available history.

## Give one assistant a fresh view

```bash
h-agent run codex --session rollout --history-turns 0 \
  "Suggest two general safeguards for a release."
```

This call receives no earlier exchanges. It still saves the new question and answer on success. For a completely separate question, omit `--session`. For a parallel line of work, choose another name.

| Limit | Example | Default |
| --- | --- | --- |
| Complete exchanges | `--history-turns 5` | 3, with a maximum of 64 |
| Time since completion | `--history-age 2h` | No cutoff. Accepts minutes, hours or days |
| Rendered history size | `--history-bytes 16K` | 30 KiB, with a maximum of 1 MiB |

You can combine all three. h-agent starts with the newest eligible pairs and stops when the next pair will not fit. It presents the selected pairs oldest first. The current question stays outside the history budget. Changing a limit leaves the saved conversation intact.

## Find or forget a conversation

```bash
h-agent session list
h-agent session list --json
```

The first successful turn creates `~/.h-agent/sessions/rollout.jsonl`. Each completed exchange includes the original question, final answer, run ID and completion time. These files are private to the OS user and contain plain text.

**A session name follows you across directories, vendor accounts and profiles.** Use distinct names for separate projects. Each vendor you select can see the recalled text. Avoid putting secrets in a conversation.

When you want to delete that local copy, run `h-agent session forget rollout`. Vendor transcripts, [command logs](https://github.com/h-network/h-agent/wiki/Tools-and-logs) and backups have separate lifetimes.

## Choose where history lives

| How you work | Who keeps the conversation |
| --- | --- |
| `h-agent claude` and other native interfaces | The vendor CLI manages its own history, resume and fork. |
| `h-agent run … --session rollout` | h-agent stores a local file for your OS user. |
| [HTTP jobs](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK) with `conversation_id` | The service keeps files within the caller's authorized scope. |
| [Structured stdin](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming#supply-history-from-your-application) | Your app keeps the transcript and sends the pairs it wants considered. |

Using the same name across these stores does not synchronize them. A system such as h-mesh can keep its own conversation mapping and history while h-agent handles the selection and formatting. [Read the storage and input rules](https://github.com/h-network/h-agent/blob/main/docs/sessions.md).
