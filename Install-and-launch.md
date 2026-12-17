[Home](https://github.com/h-network/h-agent/wiki) / Install and launch

Start in a directory you trust. h-agent runs under your OS account in the current directory. A shell tool can read or change anything that account and the vendor's sandbox allow.

## Install the release

Use Bash 4 or newer. The installer targets `~/.local/bin` by default and needs no `sudo`. It installs the launcher and the four CLIs, fills in missing configuration defaults and grants trust to the current directory. Review the [installer](https://github.com/h-network/h-agent/blob/main/install.sh) before running it.

```bash
curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/main/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
command -v h-agent
h-agent --help
```

If a vendor install fails, the installer finishes the others and prints a summary before it exits with an error. Check the command you intend to use with `command -v claude`, `command -v codex`, `command -v agy` or `command -v grok`.

## Keep your existing setup

Already have a vendor CLI? This installs the launcher and helpers while leaving vendor installations and configuration alone.

```bash
curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/main/install.sh | \
  H_AGENT_INSTALL_CLIS=0 H_AGENT_SEED_CONFIG=0 bash
export PATH="$HOME/.local/bin:$PATH"
```

Add the `export PATH` line once to your shell startup file if new terminals cannot find h-agent. Skipping configuration also skips installation of global capture hooks. See [Tools and logs](https://github.com/h-network/h-agent/wiki/Tools-and-logs).

| Feature | Requirements |
| --- | --- |
| Interactive launch | Bash 4+ and the selected vendor CLI on `PATH` |
| `run`, `session`, `serve` | Python 3.10+ on POSIX, standard library only |
| Tuning profiles and shared MCP registry | `jq` |
| Endpoint probe | `curl` and `jq` |

Standalone sessions work without Redis or a background service.

## Choose a CLI

**Set the approval policy first.** h-agent adds unattended flags to direct launches and `run` by default. Set `AGENT_SKIP_PERMISSIONS=0` to let the vendor decide. Existing vendor configuration can still approve tools automatically.

```bash
export AGENT_SKIP_PERMISSIONS=0
```

Use the row for your CLI. An existing login normally works as-is. The sign-in command delegates to the vendor. [Local inference](https://github.com/h-network/h-agent/wiki/Local-inference) has a separate setup.

| Assistant | Sign in if needed | Open the native interface | Ask once |
| --- | --- | --- | --- |
| Claude Code | `h-agent claude auth login` | `h-agent claude` | `h-agent run claude "Explain this project."` |
| Codex | `h-agent codex login` | `h-agent codex` | `h-agent run codex "Find the test command."` |
| Antigravity CLI | `h-agent agy login` | `h-agent agy` | `h-agent run agy "Summarize the README."` |
| Grok Build | `h-agent grok login` | `h-agent grok` | `h-agent run grok "Locate the entry point."` |

Run Codex from a trusted Git checkout. With no CLI name, `h-agent` uses `AGENT_CLI` or defaults to Claude. Use `h-agent --help` for the wrapper and `h-agent codex --help` for a vendor's own flags.

## Reopen or fork a native conversation

```bash
AGENT_RESUME=1 h-agent claude
h-agent fork claude
```

The first command resumes the latest native conversation. The second asks Claude to fork the latest conversation, leaving the original in place. You can supply a native session ID after the CLI name. The launcher also exposes `fork codex` and `fork grok` where the vendor supports them. Local Grok uses a temporary home and cannot resume or fork across launches.

For Grok, the directory prompt is separate from tool approvals. With unattended defaults and no explicit `GROK_FOLDER_TRUST`, h-agent sets it to `0`. Use `GROK_FOLDER_TRUST=1 h-agent grok` to request the directory check. Only enable unattended operation in trusted projects.

To change vendors mid-conversation, start a [named session](https://github.com/h-network/h-agent/wiki/Sessions-and-context) with `h-agent run`.

## Try the development version

**Develop only** · REST v1, the TypeScript SDK and browser demo

Use the matching installer and source ref together. This installs the development launcher into the same default prefix. The SDK and demo have [separate build steps](https://github.com/h-network/h-agent/wiki/HTTP-API-and-SDK).

```bash
curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/develop/install.sh | \
  H_AGENT_VERSION=develop bash
```

To switch back, run the release installer above. For a separate install directory or an offline package, see the [installation options](https://github.com/h-network/h-agent/blob/develop/README.md#install).
