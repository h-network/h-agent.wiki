[Home](https://github.com/h-network/h-agent/wiki) / REST API and streaming

[REST guide](https://github.com/h-network/h-agent/blob/develop/docs/serve.md) · [OpenAPI 3.1](https://github.com/h-network/h-agent/blob/develop/api/v1/openapi.yaml) · [Browser walkthrough](https://github.com/h-network/h-agent/wiki/Feature-tour#continue-in-the-browser)

Use Bash, curl and jq. You can follow this example without an SDK. For the built-in browser experience, use `h-agent serve --client web ospf` with the [web package installed](https://github.com/h-network/h-agent/blob/develop/docs/install.md#choose-an-interface).

## Start a local service

**Terminal A** · Work in an isolated, trusted Git checkout. Sign in to Codex or substitute your preferred CLI. The bearer grants access to the whole served agent, including its conversations and enabled management operations. [Review permissions](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#permissions) before starting.

```bash
AGENT_CLI=codex AGENT_SKIP_PERMISSIONS=0 AGENT_CAPTURE=0 h-agent serve --port 8765 ospf
```

Keep it running. The server prints the temporary token file path on a fresh setup. If you previously used `h-agent setup serve ospf`, use the [saved file](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#https-and-persistent-credentials). With no fixed port, use the actual address printed by the server.

**Terminal B** · On the same host or inside the same container, keep shell tracing off. Run this line on its own and enter the file path at the prompt.

```bash
read -r -p 'Token file path: ' token_file
```

Define this helper once. It reads the bearer from the file and sends the header to curl on standard input.

```bash
agent_api() {
  local path=$1
  shift
  curl -q --noproxy '*' -fsS -H @- "$@" "http://127.0.0.1:8765/api/v1$path" <<EOF_HEADER
Authorization: Bearer $(cat "$token_file")
EOF_HEADER
}
curl -q --noproxy '*' -fsS http://127.0.0.1:8765/healthz
agent_api /capabilities | jq '{session, provider, limits}'
```

Health is public. The authenticated request should report `ospf` and your chosen provider.

## Submit a job and follow it

```bash
job=$(agent_api /runs -H 'Content-Type: application/json' --data '{"prompt":"What is OSPF?"}') &&
  id=$(jq -er .run_id <<<"$job") &&
  agent_api "/runs/$id/events" -N &&
  agent_api "/runs/$id" | jq '.result | {status, provider, response}'
```

The stream ends with a terminal event. Check the same run ID with GET if the stream disconnects. Use `?after=N` to resume after the last processed sequence. HTTP 410 means that part of the stream has expired. Use GET while the job remains available.

## Discover choices and read history

```bash
agent_api /capabilities | jq '.providers | keys'
agent_api /sessions/ospf/history | jq '.exchanges'
```

Only successful stored turns enter history. A busy agent returns HTTP 409. A startup timeout can leave the outcome uncertain. Use an [idempotency key](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#recover-a-lost-submission) on the original request for retry protection while that job remains cached. The protection ends after eviction or a server restart.

## Connect another client

- [Send a file](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#send-and-receive-files) by uploading the bytes first. Submit the returned attachment ID with the prompt. h-agent gives the CLI a file path. Tools can still open and quote the contents.
- [Enable HTTPS](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#https-and-persistent-credentials) with a certificate, private key and persistent bearer before listening outside loopback.
- [Pair a native device](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#pair-a-native-device) over TLS with a short-lived code. Each device gets a revocable credential. The browser gateway stays on loopback.
- [Choose another CLI](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#switch-cli-without-losing-the-conversation) for a single request while keeping the conversation.

## Stop the example

Press **Ctrl+C** in Terminal A. The in-memory job cache goes away. The saved `ospf` conversation remains available to the CLI.
