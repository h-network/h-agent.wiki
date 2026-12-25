[Home](https://github.com/h-network/h-agent/wiki) / Install and launch

Start in a trusted Git checkout with Bash 4+, curl and Python 3.8+. Install jq for the examples. The web and Telegram clients need Python 3.10+.

**Use an isolated environment.** Agents run with your OS permissions. The launcher defaults to unattended operation. Even with `AGENT_SKIP_PERMISSIONS=0`, seeded Codex settings can grant full access. [Review the permission settings](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#permissions).

## Install the release

Choose one version. Both installers use `~/.local/bin` and try to install the vendor CLIs.

```bash
installer=$(curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/main/install.sh) &&
  H_AGENT_VERSION=main bash -c "$installer"
```

## Try the development version

For the [recorded walkthrough](https://github.com/h-network/h-agent/blob/develop/docs/demo.md), use this version with the web UI and Telegram.

```bash
installer=$(curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/develop/install.sh) &&
  H_AGENT_VERSION=develop H_AGENT_INSTALL_UI=web bash -c "$installer"
```

## Keep your existing setup

Add `H_AGENT_INSTALL_CLIS=0` before `bash` in the installer command to use vendor CLIs already on your PATH. The installer preserves existing account settings. Native logins outside h-agent’s account directories stay separate. [Installation options](https://github.com/h-network/h-agent/blob/develop/docs/install.md#choose-an-interface)

```bash
command -v h-agent
h-agent --help
```

If Bash cannot find h-agent, run `export PATH="$HOME/.local/bin:$PATH"` in that terminal. To enable [Tab completion](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#bash-completion) manually, run `source "$HOME/.local/share/bash-completion/completions/h-agent"`.

## Choose a CLI

Pick one row. The login command selects the default account. For local inference, [probe your endpoint](https://github.com/h-network/h-agent/wiki/Local-inference) instead.

| CLI | Sign in | Open its terminal |
| --- | --- | --- |
| Claude Code | `h-agent account login claude` | `h-agent claude` |
| Codex | `h-agent account login codex` | `h-agent codex` |
| Grok Build | `h-agent account login grok` | `h-agent grok` |
| Antigravity | `h-agent account login agy` | `h-agent agy` |

For a single answer, try the following with Codex or substitute the CLI you chose.

```bash
h-agent run codex "What does OSPF stand for?"
```

## Reopen or fork a native conversation

`h-agent claude --resume` opens Claude’s picker. `h-agent fork claude` asks the CLI to copy its latest native conversation. Codex and Grok also support [native fork](https://github.com/h-network/h-agent/blob/develop/docs/cli.md#resume-and-fork).

To continue across different CLIs, [use a named h-agent session](https://github.com/h-network/h-agent/wiki/Sessions-and-context).
