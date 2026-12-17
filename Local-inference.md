[Home](https://github.com/h-network/h-agent/wiki) / Local inference

Choose a model on your own server and keep the CLI you prefer. Claude Code, Codex and Grok Build each need a different API route. A server that lists the model may still lack the route your CLI uses.

## Check the server first

Use a trusted vLLM or Ollama endpoint. The probe requires `curl` and `jq`. It lists models, then sends a small generation request to each supported route. If you omit the model ID, it tries the first model listed.

```bash
h-agent probeProvider http://127.0.0.1:8000
```

| CLI | What the server needs |
| --- | --- |
| Claude Code | Anthropic Messages at `/v1/messages` |
| Codex | Responses at `/v1/responses` |
| Grok Build | Chat Completions at `/v1/chat/completions` |
| agy | Uses a different protocol. h-agent skips it during the probe and rejects local launches. |

**3 of 4** is the highest possible score. A server offering only Chat Completions can support Grok Build. An overall exit code of zero means at least one requested route passed. To require a particular route, use `--cli`.

## Run a real prompt

For this Ollama example, your server must already serve `qwen3:8b`. For vLLM, use its root URL and exact served model ID. You can also use the two exports printed by a successful probe. Run this in a fresh shell without account or model overrides.

```bash
export AGENT_PROVIDER_URL=http://127.0.0.1:11434/v1
export AGENT_PROVIDER_MODEL=qwen3:8b

h-agent probeProvider --cli grok "$AGENT_PROVIDER_URL" "$AGENT_PROVIDER_MODEL" &&
  h-agent run grok "Reply with the single word READY."
```

Both the server root and a trailing `/v1` work. Supply an optional `AGENT_PROVIDER_TOKEN` through your environment. Use HTTPS when sending a token over a network. Leave `AGENT_ACCOUNT`, `AGENT_MODEL` and `--model` unset.

The probe checks response format. Test a real prompt and a representative tool call before relying on streaming or tools. h-agent uses the vendor you requested and never silently switches CLIs. Native tools, extensions and MCP servers may have their own network access.

**Local Grok** uses a private, temporary home. For continuity between launches use [`--session`](https://github.com/h-network/h-agent/wiki/Sessions-and-context). **Local Claude** defaults to a 4,096-token output budget. Allow room in the server's context window for the prompt, instructions and tools.

To return to vendor settings in this shell, clear the endpoint overrides.

```bash
unset AGENT_PROVIDER_URL AGENT_PROVIDER_MODEL AGENT_PROVIDER_SMALL_MODEL AGENT_PROVIDER_TOKEN
```

## Compare the cost of the same task

In the [published local tests](https://github.com/h-network/h-agent/blob/develop/benchmarks/results/2026-12-17/README.md), the text `ls -l` took just **3 tokens**. A listing of ten generated files took **305 tokens** in long format or **70 tokens** as names only. Asking a CLI to run it also sends instructions, tool descriptions and results across requests.

| CLI | Median tokens on 8B | Correct answers | Median tokens on 35B | Correct answers |
| --- | ---: | ---: | ---: | ---: |
| Claude Code | 5,726 | 3/3 | 6,425 | 3/3 |
| Codex | 9,412 | 3/3 | 9,835 | 3/3 |
| Grok Build | 4,813 | 3/3 | 5,172 | 2/3 |

These are full turns for the same ten-file task, with three trials per CLI and model. Results depend on the model, task and CLI version. For a known read-only command, you can often save a tool round trip by [piping just the useful output](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming) into the initial prompt.

[Compare code review, Linux and routing tasks](https://github.com/h-network/h-agent/blob/develop/benchmarks/results/README.md) · [Run the benchmark suite](https://github.com/h-network/h-agent/blob/develop/benchmarks/README.md)
