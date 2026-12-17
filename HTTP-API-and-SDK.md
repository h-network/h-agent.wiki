[Home](https://github.com/h-network/h-agent/wiki) / HTTP API and SDK

Use `h-agent serve` when an application needs to submit a job, follow progress, cancel work or continue a conversation. For one local subprocess, [`h-agent run`](https://github.com/h-network/h-agent/wiki/Scripts-and-streaming) is enough.

| Installed version | Service paths | What you can do |
| --- | --- | --- |
| [main](https://github.com/h-network/h-agent/blob/main/docs/middleware.md) | `/api` | Submit, inspect, stream and cancel jobs. List and forget conversations. |
| [develop](https://github.com/h-network/h-agent/blob/develop/api/v1/README.md) | `/api` and `/api/v1` | Also discover capabilities, select approved accounts and profiles, page through history and use the SDK. |

## Start a local service

**Anyone holding an authorized token can ask a CLI to run shell commands as the service user.** Use an isolated environment, a clean home and a trusted workspace. The workspace sets the current directory and provides no filesystem confinement. The service defaults to `AGENT_SKIP_PERMISSIONS=0`. Check persistent vendor settings separately.

In Bash, start in a trusted Git checkout with the chosen CLI installed and signed in. This example uses Python 3.10+, `curl` and `jq`. Keep using the same shell for the commands below.

```bash
demo_token=$(python3 -c 'import secrets; print(secrets.token_hex(32))')
root=http://127.0.0.1:8765
H_AGENT_SERVE_TOKENS=$(printf '{"%s":"demo"}' "$demo_token") \
  h-agent serve --workspace "$PWD" --allow-launch --port 8765 &
service_pid=$!
```

The listener is restricted to loopback. Once it starts, check liveness and define a helper that supplies the token in the Authorization header. Only `/healthz` is public.

```bash
curl -fsS "$root/healthz"
hagent_request() {
  printf 'Authorization: Bearer %s\n' "$demo_token" | curl -fsS -H @- "$@"
}
api="$root/api"
```

## Submit a job and follow it

```bash
run_id=$(hagent_request "$api/runs" -H 'Content-Type: application/json' \
  -d '{
    "provider": "claude",
    "conversation_id": "checkout",
    "prompt": "Our limit is 20 requests per minute. Suggest one boundary test."
  }' |
  jq -er '.run_id')
hagent_request -N "$api/runs/$run_id/events?after=0"
hagent_request "$api/runs/$run_id" |
  jq '{status, answer: .result.response, error: .result.error}'
```

The first request returns a job ID. The second follows server-sent events until completion. The last fetches the outcome. Reuse `conversation_id` with the next question, even when changing CLI. The service selects prior turns for you.

| To… | Use |
| --- | --- |
| Resume after event 5 | `GET /api/runs/{run_id}/events?after=5` |
| Stop a job | `POST /api/runs/{run_id}/cancel`, then check status |
| List conversations | `GET /api/sessions` |
| Forget one after its jobs finish | `DELETE /api/sessions/{id}` |

Disconnecting a stream leaves the job running. For a replay gap, fetch the job status. Each token owns its jobs. Tokens mapped to the same scope share committed conversations. Local CLI sessions with the same name are separate.

An `Idempotency-Key` can protect a retry while the job is retained. A restart loses jobs, replay buffers and keys. Committed conversation files survive. Check for side effects before resubmitting a lost job.

## Discover choices and read history

**Develop only.** Use the [matching development installer](https://github.com/h-network/h-agent/wiki/Install-and-launch#try-the-development-version) before starting the service. Both routes use the same job and session store on that server.

```bash
hagent_request "$root/api/v1/capabilities" | jq '.providers'
hagent_request "$root/api/v1/sessions/checkout/history?limit=5" | jq '.exchanges'
```

Discovery makes no model call. Installed binaries and prepared login directories cannot establish model access. The history endpoint returns committed pairs, oldest first within the page. Use `next_cursor` as `before` for older pages. Page size only controls display. See [account and profile grants](https://github.com/h-network/h-agent/blob/develop/docs/service-policy.md) and the [OpenAPI contract](https://github.com/h-network/h-agent/tree/develop/api/v1).

## Continue from Node or a browser

**Develop only.** In the same shell, move to the root of an h-agent `develop` checkout. Build the SDK with Node.js 20+ and npm. The SDK ships in the repository as an unpublished package. Pass it the server root without an API suffix.

```bash
(cd sdk && npm ci && npm run build)
H_AGENT_URL="$root" H_AGENT_TOKEN="$demo_token" \
  node sdk/examples/run.mjs checkout codex "What limit did I give the previous assistant?"
```

The Node example attaches to the `checkout` conversation through the SDK. It streams progress and prints the final answer once. [See the TypeScript example](https://github.com/h-network/h-agent/blob/develop/sdk/README.md#one-conversation).

For a browser, follow the [web demo setup](https://github.com/h-network/h-agent/blob/develop/examples/web/README.md#run-it-locally) in a separate session after stopping this example. The demo uses a bearer you provide, serves the SDK and API on one origin, and keeps the token in memory until reload.

## Stop the example

```bash
kill "$service_pid"
unset demo_token service_pid api root run_id
unset -f hagent_request
```

Stopping the server leaves successful conversations on disk. [Read the service guide](https://github.com/h-network/h-agent/blob/develop/docs/middleware.md) for retention, isolation and history limits.
