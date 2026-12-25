[Home](https://github.com/h-network/h-agent/wiki) / **Hands-on tour** · [develop](https://github.com/h-network/h-agent/tree/develop)

[Watch the 2:16 walkthrough](https://github.com/h-network/h-agent/blob/develop/assets/demo/handoff.mp4?raw=true) · [Follow the exact terminal commands](https://github.com/h-network/h-agent/blob/develop/docs/demo.md)

**Tell Claude about a router. Ask Codex to change one fact. Then ask for the new value in the browser, over HTTP or in Telegram.** The router is fictional. You can do the whole handoff without connecting to any network equipment.

| Pick a demo | What you can verify |
| --- | --- |
| [Install](#install) → [Sign in](#sign-in) → [Hand off a conversation](#hand-off-a-conversation) | Two different CLIs remember the same facts. One login also works. |
| [Stream the answer](#stream-the-answer) · [Control recall](#control-recall) | See which turns were sent, what came back and what was saved. |
| [Use the API](#use-the-api) · [Browser](#continue-in-the-browser) · [Telegram](#continue-in-telegram) | Share the same conversation with another client. |
| [Switch accounts](#switch-accounts) · [Tune a launch](#tune-a-launch) · [Try local inference](#try-local-inference) | Change the login, settings or model endpoint independently. |
| [Call an MCP tool](#call-an-mcp-tool) · [Inspect command logs](#inspect-command-logs) | Verify a real tool call with a value generated on your machine. |
| [Open a native session](#open-a-native-session) · [Clean up](#clean-up) | Resume or fork in a vendor CLI, then remove the tour transcripts. |

**Presenting this live?** Do the install and sign-in ahead of time. Start at the handoff, show the JSON history count, then ask for the router ID from a second client. Each optional demo below has its own check.

## Install

Use a fresh Bash shell on Linux with Git, curl, jq and Python 3.10+ for the full tour. Run the blocks in order in the same shell unless you see **Terminal B**. Use a disposable user or container. The installer configures the current directory as trusted for Claude, and real provider calls may consume credits.

This installs **develop** for the current user. Both the script URL and `H_AGENT_VERSION` below select the development branch.

```bash
tour_dir=$(mktemp -d /tmp/ospf-XXXXXXXX) && cd "$tour_dir" && git init -q
tour=${tour_dir##*/}
printf 'Tour session: %s\n' "$tour"

installer=$(curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/develop/install.sh) &&
  H_AGENT_VERSION=develop H_AGENT_INSTALL_UI=web bash -c "$installer"
export PATH="$HOME/.local/bin:$PATH"
command -v h-agent
h-agent --help
h-agent serve --help
```

Look for `run`, `setup` and `serve`. If they are missing, use `type -a h-agent` to check which install your shell found. This version of the command installs the browser and Telegram clients. To keep the vendor CLIs already on your PATH, add `H_AGENT_INSTALL_CLIS=0` before `bash`.

```bash
export AGENT_SKIP_PERMISSIONS=0 AGENT_MCP=0 AGENT_CAPTURE=0
export AGENT_CLI=claude
other=codex
```

These settings leave approvals to each CLI and skip h-agent's MCP registry and capture hooks for the first demos. **This is still a real agent running as you.** The seeded Codex configuration allows unattended access. Vendor tools, plugins and native MCP servers may still be available. A working directory alone provides no sandbox.

## Sign in

Check the installed binaries with `claude --version`, `codex --version`, `grok --version` and `agy --version`. Only the CLIs you use need to be installed and signed in.

For the two-CLI demo, run these separately. Use the `default` name in setup. Claude accepts an OAuth token from `claude setup-token`. You can also press Enter at the hidden prompt and choose native sign-in. Codex prints a device code for browser login.

```bash
h-agent setup claude
```

```bash
h-agent account login codex
h-agent account status codex default
```

**Only one login?** Set both `AGENT_CLI` and `other` to that CLI. For example, with Codex alone use `export AGENT_CLI=codex` and `other=codex`. For a self-hosted model, jump to [Try local inference](#try-local-inference).

| CLI | Interactive setup | Open its own interface |
| --- | --- | --- |
| Claude Code | `h-agent setup claude` | `h-agent claude` |
| Codex | `h-agent setup codex` | `h-agent codex` |
| Grok Build | `h-agent setup grok` | `h-agent grok` |
| agy | `h-agent setup agy` | `h-agent agy` |

Try a single question and a prompt piped from another program. Each invocation ends after one answer.

```bash
h-agent run "What does OSPF stand for? One line."
printf '%s\n' 'What is a router ID? One line.' | h-agent run "$other" -
```

To try all four CLIs, also run `h-agent run grok "What does OSPF stand for?"` and `h-agent run agy "What does OSPF stand for?"` after signing in. Use `h-agent` alone to open the interface selected by `AGENT_CLI`.

## Hand off a conversation

Give the facts only once. The second CLI gets them from the named session.

```bash
h-agent run --session "$tour" \
  "Our fictional router is R1, ID 10.0.0.1, OSPF area 0. Just acknowledge."
h-agent run "$other" --session "$tour" \
  "Move it to area 10 in our notes only. Repeat its name, ID, old area and new area."
```

**Look for R1, 10.0.0.1 and the change from area 0 to 10.** Ask for the router name in a fresh session. The reliable evidence is the history count, even if a model guesses.

```bash
h-agent run --session "$tour-other" --json \
  "Which router did we name? Say unknown if you have no record." |
  jq '{status,history_turns_included,response}'
h-agent session list
h-agent session list --json | jq .
jq . "$HOME/.h-agent/sessions/$tour.jsonl"
```

The file should contain the two prompts and their replies. Check for `history_turns_included: 0` in the response from the other session. The two session names are independent of the CLI, account and current directory. Saved prompts and replies are plaintext under `~/.h-agent/sessions/`. Choose a different name for private work. Switching providers sends the selected history to the next provider.

## Stream the answer

```bash
h-agent run --session "$tour" --stream \
  "Give just the current hostname, router ID and area. Do not use tools." |
  tee "$tour_dir/stream.jsonl"
jq -c 'select(.type=="run.completed") |
  {provider,model,duration_ms,history_turns_included,history_bytes_included,context_tokens,response}' "$tour_dir/stream.jsonl"
```

Look for `run.started`, numbered progress events and one terminal event. On the first pass, the run should recall two turns. Use `run.completed.response` for the answer. Concatenating deltas, complete messages and the final response can print it more than once. History bytes count the quoted text h-agent added. The latest model input can include tool results and system instructions. Missing counters appear as `null` in this filter. [Interpret the figures](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#measuring-a-headless-turn).

`--json` returns just the final object. `--stream` streams output. Send a follow-up as another run after this one finishes.

## Control recall

```bash
h-agent run "$other" --session "$tour" --json \
  --history-turns 1 --history-bytes 16K --history-age 2h \
  "Repeat the current router name, ID and area in one sentence." |
  jq '{history_turns_included,history_truncated,response}'
jq -c '{completed_at,prompt}' "$HOME/.h-agent/sessions/$tour.jsonl"
```

Expect one recent exchange and `history_truncated: true` on a fresh walkthrough. The file still contains all four successful exchanges. By default h-agent recalls up to three complete exchanges within 30 KiB, with no age limit. Zero recall still saves a successful turn.

```bash
h-agent run --session "$tour-other" --history-turns 0 --json \
  "Say hello." | jq '{history_turns_included,response}'
```

An application can supply its own history instead. This example creates no h-agent session file.

```bash
h-agent run --input-format json --json - <<'REQUEST'
{"prompt":"Which router?","history":[
  {"role":"user","content":"Our spare router is R2."},
  {"role":"assistant","content":"Understood."}
]}
REQUEST
```

To branch from an earlier exchange, [copy through a saved turn](https://github.com/h-network/h-agent/wiki/Sessions-and-context#fork-from-an-earlier-turn). The copy gets its own session name.

## Use the API

**Terminal A** · Keep the tour shell open. The server uses this directory and the same session. `--manage read` adds read-only management views for this demo. You can omit it for ordinary chat.

```bash
h-agent serve --port 8765 --manage read "$tour"
```

**Terminal B** · Open another Bash shell on the same host or inside the same container. Copy the temporary token **file path** printed by Terminal A. Anyone with the bearer can run the agent and access its served conversations. Keep shell tracing off.

```bash
base=http://127.0.0.1:8765
read -r -p 'Token file path: ' token_file
```

```bash
api() {
  local path=$1
  shift
  curl -q --noproxy '*' -fsS -H @- "$@" "$base/api/v1$path" <<EOF
Authorization: Bearer $(cat "$token_file")
EOF
}
post() {
  api "$1" -H 'Content-Type: application/json' --data "$2"
}
curl -q --noproxy '*' -fsS "$base/healthz"
api /capabilities | jq '{session,provider,providers:(.providers|keys),limits}'
session=$(api /capabilities | jq -er .session)
```

Health should return `{"ok":true}`. Check that `session` matches the printed tour name. Now submit a prompt, follow server-sent events (SSE) and fetch the result.

```bash
id=$(post /runs '{"prompt":"Give the router name, ID and current area from our notes."}' |
  jq -er .run_id) &&
  api "/runs/$id/events" -N
api "/runs/$id" | jq '.result | {status,provider,response}'
```

The answer should still say **R1, 10.0.0.1, area 10**. Replay after sequence 1, check the last two exchanges and inspect the management views.

```bash
api "/runs/$id/events?after=1" -N
api "/sessions/$session/history?limit=2" | jq .
api /accounts | jq .
api /profiles | jq .
api /mcp | jq .
api /mcp/templates | jq .
api '/log?limit=5' | jq .
```

An empty registry or log is fine. To choose another signed-in CLI for one request, try `post /runs '{"provider":"codex","prompt":"Repeat the current area."}'` and follow the returned run ID. Omit `provider` to use the server default.

Try a fork and rename. This block deletes only the copy it just created. The original conversation stays available to the CLI.

```bash
post "/sessions/$session/fork" "{\"conversation_id\":\"$session-copy\"}" &&
  post "/sessions/$session-copy/rename" "{\"conversation_id\":\"$session-draft\"}" &&
  api /sessions | jq . &&
  api "/sessions/$session-draft" -X DELETE
```

To test Stop, start a separate one-shot job and immediately request cancellation. If it already finished, cancel returns HTTP 409. Check the final event either way.

```bash
job=$(post /runs '{"store":false,"prompt":"Draft a 20-line glossary of OSPF terms."}' |
  jq -er .run_id) && {
  api "/runs/$job/cancel" -X POST || echo 'Check the run status below.'
  api "/runs/$job/events" -N
}
```

Only one job can run at a time. A second submission gets `409 busy`. A `503 startup_timeout` leaves the outcome uncertain, so avoid automatic retries. If replay returns 410, read the run by ID. Recent jobs are held in memory. Saved sessions survive a restart. For production clients, see [keyed submission retries](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#recover-a-lost-submission), [file uploads and downloads](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#send-and-receive-files) and [pairing a device over HTTPS](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#pair-a-native-device).

Return to **Terminal A** and press **Ctrl-C**. Continue there for the remaining demos. See the [REST guide](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#management) for opt-in account management, probes, MCP templates, logs and local consent, or the [OpenAPI specification](https://github.com/h-network/h-agent/blob/develop/api/v1/openapi.yaml) for all operations.

### Optional management checks

The server above grants the `read` group. To test another group, restart Terminal A with the indicated `--manage` value instead. Update `token_file` in Terminal B after each restart. Every bearer holder gets those rights. Only enable the group you need.

| Group | Check in Terminal B |
| --- | --- |
| `read,log` | `api '/log?limit=5'` can now include captured command text. The tour starts with capture off. |
| `accounts` | `post /accounts/codex/work/prepare '{}'` then `api /accounts/codex/work/status`. Preparation creates a private directory. |
| `probe` | After [saving the local profile](#try-local-inference), use `post /probe "{\"profile\":\"$session-local\"}"` and follow the job as above. |
| `read,mcp` | `api /mcp/templates` lists approved templates. With an unused template called `docs`, try `post /mcp '{"template":"docs"}'`, verify with `api /mcp`, then remove the new entry with `api /mcp/docs -X DELETE`. |
| `host` | `post /host-requests '{"action":"tui","provider":"claude"}'` asks for a local decision. In a separate host shell, run `h-agent serve --requests` and `h-agent serve --deny ID` with the printed request ID. |

For a handoff you actually want, `h-agent serve --consent ID` requires confirmation in a local terminal. Success means the terminal took over. The service cannot tell when that program finishes. Stop the test server before continuing.

## Continue in the browser

Stop the API server first. From Terminal A on the computer running your browser, launch the same conversation with the [web package](https://github.com/h-network/h-agent/blob/develop/docs/install.md#choose-an-interface).

```bash
h-agent serve --client web "$tour"
```

Open the URL inside the private file named by the launcher. The link works once within two minutes. Click the clock beside the message box to check the earlier exchanges. Ask **How do we move R1 back to area 0? Only describe the steps.** Wait for the reply, then stop the server with Ctrl+C.

```bash
tail -1 "$HOME/.h-agent/sessions/$tour.jsonl" | jq
```

Look for your browser question and the final reply together. The [browser gateway](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#local-web-ui) listens on loopback. Native devices use the separate HTTPS API.

## Continue in Telegram

The installer normally downloads h-ui. If the client is missing, repeat the [install step](#install) with `H_AGENT_INSTALL_CLIS=0` to keep the vendor CLIs.

Use a dedicated [BotFather](https://t.me/BotFather) bot with no other poller or webhook. The authorized chat can use the agent's tools and workspace. Telegram receives your messages even if the model runs locally.

```bash
h-agent setup telegram tour
```

Enter the bot token at the hidden prompt. Accept automatic pairing, open the link in your private chat, press **Start**, then verify the chat ID and confirm in the terminal.

```bash
h-agent serve --client telegram:tour "$tour"
```

1. Send `/menu` and choose a CLI you signed in to.
2. Ask **Which router, ID and area are in our notes?** Check for the same three facts.
3. Send **Remember the verification word JUNIPER-97. Just acknowledge.** Wait for the reply.
4. Check `/history` for the exchange and `/usage` for provider counters. Tap **Stop** or send `/cancel` during a longer request.

| In your private chat | What to check |
| --- | --- |
| `/help`, `/menu`, `/status`, `/settings` | Available actions, active session, CLI and settings |
| `/cli codex`, `/model`, `/effort` | Switch CLI, list model choices and inspect supported effort levels. A local endpoint may fix the model. |
| `/memory 2`, `/recall off`, `/recall on`, `/memory default` | Change how many previous turns are recalled, then restore the default. |
| `/activity on`, `/activity off` | Show or hide tool progress. |

Stop the server with **Ctrl-C**, then ask from the shell.

```bash
h-agent run "$other" --session "$tour" "What verification word did I send?"
```

Look for **JUNIPER-97**. The bot name selects a pairing. The session name selects the conversation. To run another bot, use a different token, pairing name and session. [Telegram setup and storage](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#telegram-setup)

### Hear the reply

With the previous poller stopped, install offline Bryce once and start the bot with voice enabled.

```bash
h-agent setup voice &&
  h-agent serve --client telegram:tour --voice "$tour"
```

In Telegram, send `/voice full` to hear a long reply as consecutive notes, `/voice on` for one note or `/voice off` for text. The optional [Edge voice](https://github.com/h-network/h-agent/blob/develop/docs/serve.md#spoken-replies) sends the spoken text to Microsoft. Stop the bot before continuing.

## Switch accounts

To try two logins for the same provider, run `h-agent setup claude` again. Choose `work` at the profile-name prompt, then enter a second token or choose native login. Each name has its own CLI configuration directory.

```bash
h-agent account list
h-agent account list claude
h-agent run claude --account work "Reply with READY."
AGENT_ACCOUNT=work h-agent claude
```

Exit the interactive CLI before continuing. For the individual steps with Codex, try the commands below if you have a second login.

```bash
h-agent account prepare codex work
h-agent account login codex work
h-agent account status codex work
```

`prepare` creates a directory. `list` shows account names. Neither proves sign-in. Claude and Grok can save a token in a private plaintext file. Codex manages its credentials. agy uses its single native login. [Account details](https://github.com/h-network/h-agent/blob/develop/docs/profiles.md#vendor-accounts)

## Tune a launch

An account chooses a login. A launch profile chooses defaults such as effort, model and tool preferences. A session chooses the transcript. Try a temporary profile with a unique name.

```bash
profiles="${XDG_CONFIG_HOME:-$HOME/.config}/h-agent/profiles"
(umask 077 && mkdir -p "$profiles" &&
  printf '%s\n' '{"effort":"medium","skip_permissions":false}' > "$profiles/$tour.json")
h-agent profile check "$tour"
h-agent --profile "$tour" run --json "Define OSPF in one sentence."
h-agent --profile "$tour" run --effort '' "Define a link cost."
```

The last command asks for the CLI’s own effort default. To choose a model for one hosted turn, use `h-agent run claude --model sonnet "Say hello."` with a model your account supports. [Launch profile fields](https://github.com/h-network/h-agent/blob/develop/docs/profiles.md#launch-profiles)

## Try local inference

Use the base URL of your own compatible server. The probe lists models and sends small inference requests. Save the model you want and check the route you plan to use.

```bash
endpoint=http://127.0.0.1:8000
h-agent probeProvider "$endpoint"
h-agent probeProvider "$endpoint" --save-profile "$tour-local"
h-agent --profile "$tour-local" probeProvider
```

If Claude shows `OK` for Messages, try the command below. For Responses use `codex`, or for Chat Completions use `grok` with a token-free endpoint. agy has no local route.

```bash
h-agent --profile "$tour-local" run claude --json \
  "In one sentence, what does OSPF calculate?" | jq '{provider,model,status,response}'
```

To test just one route, run `h-agent probeProvider --cli codex "$endpoint"`. You can also pass the exact model ID after the URL. Check the endpoint and model printed by the launcher. A local route selects where inference goes. The CLI and its tools may still make other network requests. To repeat the handoff entirely on this endpoint, set `export AGENT_LAUNCH_PROFILE="$tour-local"` and choose only CLIs that passed the probe. Run `unset AGENT_LAUNCH_PROFILE` afterwards.

## Call an MCP tool

This demo needs Claude and a model that supports tools. The project's [marker server](https://github.com/h-network/h-agent/blob/develop/tests/offline/marker.py) generates a fresh random string only when called. Use a separate registry so you can test without changing your usual entries.

```bash
export AGENT_MCP_FILE="$tour_dir/mcp.json"
curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/develop/tests/offline/marker.py \
  -o "$tour_dir/marker.py" &&
  h-agent mcp add lab -- python3 -I "$tour_dir/marker.py" "$tour_dir/proof"
h-agent mcp list
```

```bash
AGENT_MCP=1 AGENT_CLAUDE_TOOLS='' ENABLE_TOOL_SEARCH=false \
  h-agent run claude --stream --tools '' --permission-mode dontAsk \
  --allowedTools mcp__lab__marker \
  "Call the lab marker once. Return only its exact string." |
  tee "$tour_dir/tool.jsonl"
tail -n 1 "$tour_dir/proof"
```

Compare the last line to the final answer. A match verifies that a call reached the server even when Claude reports the tool outcome as `unknown`. A registry listing alone proves only that the entry exists.

```bash
h-agent mcp remove lab
h-agent mcp list
```

**Have a remote MCP endpoint?** Set the URL to your own trusted HTTPS endpoint. This example stores only the environment variable name in the registry. Run the prompt for a read-only inventory tool your server actually provides.

```bash
{
  read -r -p 'MCP endpoint URL: ' mcp_url
  read -r -s -p 'Bearer token: ' TOUR_MCP_TOKEN
  printf '\n'
  export TOUR_MCP_TOKEN
  h-agent mcp add inventory --url "$mcp_url" --token-env TOUR_MCP_TOKEN
  h-agent mcp list
}
```

For a Juniper server with `get_router_list`, try this read-only request. If your server uses a different tool, substitute its name and prompt, or skip the call and run just the last two cleanup lines.

```bash
AGENT_MCP=1 AGENT_CLAUDE_TOOLS='' ENABLE_TOOL_SEARCH=false \
  h-agent run claude --stream --tools '' --permission-mode dontAsk \
  --allowedTools mcp__inventory__get_router_list \
  "Call only the inventory get_router_list tool. List the returned router names."
h-agent mcp remove inventory
unset TOUR_MCP_TOKEN
```

For a token stored in a private file, replace `--token-env TOUR_MCP_TOKEN` with `--token-file "$HOME/.config/inventory.token"`. Use `h-agent codex mcp list` to inspect Codex's own registrations separately.

An empty inventory is a valid result. If the launcher says the token is empty or unreadable, it skipped that server. Check the variable name and export before retrying.

By default, h-agent asks Claude, Codex and Grok to skip provider-managed connectors. A profile with `"cloud_mcp":true` leaves discovery to the vendor. `AGENT_MCP=0` independently skips h-agent registry injection. Native entries can remain, especially with Grok, which persists registrations. agy uses its own configuration. [MCP details](https://github.com/h-network/h-agent/blob/develop/docs/tools.md#mcp-servers)

## Inspect command logs

With Claude and Perl available, preapprove `pwd` for this check. Capture logs are plaintext and can include secrets. This run uses a separate file.

```bash
export AGENT_CAPTURE_FILE="$tour_dir/commands.jsonl"
AGENT_NAME="$tour" AGENT_CAPTURE=1 AGENT_CLAUDE_TOOLS=Bash \
  h-agent run claude --permission-mode dontAsk --allowedTools 'Bash(pwd)' \
  "Use Bash to run pwd once. Return its output."
h-agent --log "$tour"
```

Look for the tour label and `pwd`. You can also filter by CLI with `h-agent --log claude` or display the whole selected file with `h-agent --log`.

## Open a native session

Try these one at a time, exiting the interactive interface between commands. Give Claude a short task in the first session.

```bash
h-agent claude
h-agent claude --resume
h-agent fork claude
```

Resume opens the native session picker. Fork starts a copy of the most recent native conversation. `h-agent fork codex` and `h-agent fork grok` ask their respective CLIs to fork. Native session IDs and h-agent transcript names belong to different stores.

The separate [configuration helpers](https://github.com/h-network/h-agent/blob/develop/docs/profiles.md#named-profiles) are useful for scripts that supply their own CLI directories. `setupConfigDir` shows the current selection. `seedProfile --export codex "$tour"` creates a separate directory and prints an export statement. It leaves the shell unchanged.

## Clean up

In **Terminal A**, stop any server first. Review the names and remove only the tour's local transcripts and launch profiles when you're finished.

```bash
printf 'Session: %s\nWorking files: %s\n' "$tour" "$tour_dir"
h-agent session forget "${tour:?}"
h-agent session forget "${tour:?}-other"
h-agent session list
```

```bash
profiles="${XDG_CONFIG_HOME:-$HOME/.config}/h-agent/profiles"
rm -f -- "$profiles/${tour:?}.json" "$profiles/$tour-local.json"
```

The temporary workspace still contains your demo files. If you tried `seedProfile`, its directory also remains. Inspect it before deleting it. Closing the tour shell clears the temporary environment choices. Accounts, bot pairings and native histories persist. For a completely fresh repeat, discard the demo container.

**Testing a checkout?** From the root of a `develop` checkout with the [test dependencies](https://github.com/h-network/h-agent/blob/develop/docs/install.md#develop), run `make test` for the automated regression suite. It uses local fixtures and needs no vendor credentials.
