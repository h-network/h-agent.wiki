[Home](https://github.com/h-network/h-agent/wiki) / Scripts and streaming

Use `h-agent run` when a script needs one answer and an exit status. It launches the selected CLI in your working directory and exits after one turn. No HTTP service is required. Start in a trusted checkout and [choose your approval settings](https://github.com/h-network/h-agent/wiki/Install-and-launch#choose-a-cli).

## Send a focused prompt

If you already know which command to run, give the assistant its output. Here Git provides the file summary up front.

```bash
{
  printf '%s\n' 'From this diff summary, suggest two areas to review.'
  git diff --stat
} | h-agent run claude -
```

Use `-` to read multiline input until EOF. This also keeps the prompt out of the launcher's argument list. Inspect what you send, especially when using a hosted model.

## Choose a result format

| Goal | Option | Standard output |
| --- | --- | --- |
| Read an answer | Default | Final response text |
| Use the result in a script | `--json` | One terminal object |
| Show live progress | `--stream` | One event per line, in sequence |

```bash
set -o pipefail
h-agent run codex --json "Which tests cover installation?" |
  jq '{status, response, usage, history_turns_included}'
```

The CLI reports diagnostics on standard error. h-agent passes through the vendor's `usage` fields when present. Missing usage means unknown. Providers may count cached or reasoning tokens differently.

## Stream without printing the answer twice

This example uses `jq` to show tool names as they arrive and the final reply once.

```bash
set -o pipefail
h-agent run agy --stream "Find the project test command." |
  jq --unbuffered -r '
    if .type == "tool.started" then "Running " + (.tool // "tool")
    elif .type == "run.completed" then .response
    elif .type == "run.failed" then .error.code
    elif .type == "run.cancelled" then "Cancelled"
    else empty end'
```

For a live preview, append `assistant.delta` fragments to a draft. Replace that draft on `assistant.message`, which may repeat the text. Some vendors only send whole messages. Use the terminal event for the final outcome. Tool events omit raw tool arguments and output.

A completed run exits `0`. Common nonzero codes include `1` for a failed run, `2` for invalid syntax, `127` for a missing executable and `130` for cancellation. With Bash `pipefail`, a failed launcher still makes the pipeline fail when `jq` succeeds.

The launcher reads its input once. If a new message arrives while the process runs, keep it in your application and send [one or two follow-ups](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#follow-ups-during-a-run) in the next call. For repeated identical tool calls, inspect [the repetition fields](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#repeated-tool-calls) before deciding whether to stop a run.

## Supply history from your application

When the caller owns the conversation, send the new prompt and complete earlier pairs on stdin. The example limits the rendered history to 16 KiB and asks for plain text back. Add `--json` or `--stream` to change only the output.

```bash
h-agent run codex --input-format json --history-bytes 16K - <<'REQUEST'
{
  "prompt": "Which status code should the test expect?",
  "history": [
    {"role": "user", "content": "The checkout API returns 429 when the rate limit is exceeded."},
    {"role": "assistant", "content": "I will check the rate limit response."}
  ]
}
REQUEST
```

Supply user/assistant pairs oldest first. An age filter requires a UTC `completed_at` on each assistant message. Plain stdin stays plain text unless you opt into JSON. Use CLI flags for recall limits. Unknown fields, duplicate keys and combining `--session` with JSON input are rejected.

h-agent formats only the selected dialogue and current prompt for the model. The caller owns persistence and retries. Save the original prompt and successful response once. Avoid prepending another transcript.

[Run reference](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#headless-runs) · [History schema and limits](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#caller-managed-history) · [Use HTTP instead](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK)
