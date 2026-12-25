[Home](https://github.com/h-network/h-agent/wiki) / Local inference

The [walkthrough](https://github.com/h-network/h-agent/blob/develop/docs/demo.md) uses a profile called `lab`. It selects the model server. The separate name `ospf` selects the conversation.

## Check the server first

Use your own server’s base URL. These commands need curl and jq. The probe lists models and sends short requests, so use an endpoint you trust.

```bash
h-agent probeProvider http://127.0.0.1:8000
```

| To use | Look for a passing route |
| --- | --- |
| Claude Code | Messages at `/v1/messages` |
| Codex | Responses at `/v1/responses` |
| Grok Build | A token-free model catalog at `/v1/models` and Chat Completions at `/v1/chat/completions` |

A single passing route can make the probe succeed. Check the row for the CLI you intend to run. agy has no local route through h-agent. For an authenticated Claude or Codex endpoint, supply `AGENT_PROVIDER_TOKEN` through the environment and keep it out of the profile.

## Save a profile

Choose a new name if you already have a `lab` profile. Confirming replacement replaces the whole profile. Choose the exact model offered by your server. If prompted, check the suggested context window against your deployment.

```bash
h-agent probeProvider http://127.0.0.1:8000 --save-profile lab
h-agent profile list
h-agent profile check lab
h-agent --profile lab probeProvider
```

`profile check` validates the file locally. The last command contacts the saved endpoint again.

## Run a real prompt

From a trusted Git checkout, try a CLI whose route passed. For example, with Codex and Claude available on the same server, use a fresh session name.

```bash
h-agent --profile lab run codex --session ospf "Our change is CHG-418. Just reply OK."
h-agent --profile lab run claude --session ospf "Did I give you a CHG number?"
```

Check the endpoint and model printed at launch. Inspect the saved turns with `jq . ~/.h-agent/sessions/ospf.jsonl`. A successful probe alone cannot verify tool behavior or the model actually served. Local routing still allows the CLI and its tools to make other network requests.

[Authentication, network access and capacity](https://github.com/h-network/h-agent/blob/develop/docs/local-inference.md) · [Inspect history](https://github.com/h-network/h-agent/wiki/Sessions-and-context)
