# h-agent

Unattended launcher for the agent CLIs — **Claude Code**, **Codex**, and
**agy** — with safe defaults, command capture, and session forking. Everything
installs into `~/.local/bin` and runs as your own user: no `sudo`, no new user,
no daemon.

This page takes you from nothing to a running agent whose commands are logged.

---

## 1. Install

One command installs `h-agent` plus the three CLIs:

```console
$ curl -fsSL https://raw.githubusercontent.com/h-network/h-agent/main/install.sh | bash
Setting up Claude Code...
✔ Claude Code successfully installed!
  Version: 2.1.302
...
Codex CLI 0.163.0 installed successfully.
...
✓ Latest available version: 1.4.2
✅ Antigravity CLI binary placed successfully at ~/.local/bin/agy
installed h-agent to ~/.local/bin/h-agent
```

Each CLI installs independently — if one fails (a dead URL, a bad release), the
installer says so and finishes the rest, then exits non-zero with a summary.

---

## 2. Add it to your PATH

```console
$ echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.bashrc" && source "$HOME/.bashrc"
$ command -v h-agent
/home/ubuntu/.local/bin/h-agent
```

---

## 3. Check it works

```console
$ h-agent --help
  ██╗  ██╗      █████╗  ██████╗ ███████╗███╗   ██╗████████╗
  ██║  ██║     ██╔══██╗██╔════╝ ██╔════╝████╗  ██║╚══██╔══╝
  ███████║     ███████║██║  ███╗█████╗  ██╔██╗ ██║   ██║
  ██╔══██║     ██╔══██║██║   ██║██╔══╝  ██║╚██╗██║   ██║
  ██║  ██║     ██║  ██║╚██████╔╝███████╗██║ ╚████║   ██║
  ╚═╝  ╚═╝     ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝   ╚═╝

  h-network/h-agent // unattended launcher for claude · codex · agy

usage: h-agent [claude|agy|codex] [args...]
       h-agent fork [claude|codex] [session-id]
       h-agent probeProvider <url> [model-id]
       h-agent --log [agent-name]

  claude   --dangerously-skip-permissions, tools limited to
           Bash/Read/Write/Edit/Glob/Grep
  agy      --dangerously-skip-permissions
  codex    --dangerously-bypass-approvals-and-sandbox
  fork     fork a session into a new one, leaving the original untouched;
           with a session id forks that one, otherwise the most recent
  probeProvider
           verify that an endpoint serves Claude's Anthropic protocol
  --log    print the capture log (AGENT_CAPTURE_FILE); optionally filtered
           to one CLI (claude/codex), AGENT_NAME label, or session id
```

(`h-agent --help` also lists every `AGENT_*` environment knob.)

---

## 4. Authenticate

`h-agent` just launches the CLIs as you, so they use your existing login. For an
unattended or container setup, export a token first (get one with
`claude setup-token`, or use an `ANTHROPIC_API_KEY`):

```console
$ export CLAUDE_CODE_OAUTH_TOKEN=sk-ant-...     # your token
```

---

## 5. Run your first agent

```console
$ h-agent claude
❯ whats in my home dir?

● Your home dir has one non-hidden item: h-agent/ (a directory).
  The rest is hidden config and state (.bashrc, .claude/, .codex/, .gemini/, ...).

# Ctrl-C to exit. Resume later with:  claude --resume <session-id>
```

---

## 6. See what the agent did

Every session and shell command is captured to
`~/.local/state/h-agent/commands.jsonl` (mode `600`, private). Read it back with
`h-agent --log`:

```console
$ h-agent --log
2026-10-18T15:28:00Z [claude] #69eb3b64 SessionStart
2026-10-18T15:28:25Z [claude] #69eb3b64 PreToolUse Bash: ls -la /home/ubuntu
2026-10-18T15:28:35Z [claude] #69eb3b64 SessionEnd
```

The `#69eb3b64` tag is the session id, so you can tell concurrent agents apart.
Capture is on by default (`AGENT_CAPTURE=0` to turn it off) and records
**commands and metadata only** — never prompts or tool output.

---

## 7. Name your agents

Spinning up several agents? Set `AGENT_NAME` and it's recorded on every entry —
then filter the log by that name:

```console
$ AGENT_NAME=researcher h-agent claude
$ h-agent --log researcher
2026-10-18T15:29:38Z [claude:researcher] #a64ed2e0 SessionStart
2026-10-18T15:29:45Z [claude:researcher] #a64ed2e0 SessionEnd
```

---

## Next steps

- **Fork a session** (leaves the original untouched): `h-agent fork` — or
  `h-agent fork <session-id>` for a specific one.
- **Other CLIs**: `h-agent codex`, `h-agent agy` (both are captured too;
  filter with `h-agent --log codex` / `h-agent --log agy`).
- **Tune behavior** via env vars — `AGENT_EFFORT` (reasoning effort, default
  `high`), `AGENT_CLI` (default CLI), `AGENT_CAPTURE`, `AGENT_CAPTURE_FILE`, and
  the `AGENT_PROVIDER_*` set for a local inference endpoint. See
  `h-agent --help`.
