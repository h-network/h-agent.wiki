[Home](https://github.com/h-network/h-agent/wiki) / Accounts and profiles

You can use the same review settings with two logins, or change the settings without signing in again.

| Choose | Example | What changes |
| --- | --- | --- |
| Account | `--account work` | Vendor login and configuration directory |
| Profile | `--profile quick` | Tuning such as effort, tools and history limits |
| Session | `--session checkout` | Which local conversation supplies previous turns |
| Label | `AGENT_NAME=reviewer` | Name shown in the [command log](https://github.com/h-network/h-agent/wiki/Tools-and-logs) |

All four are optional. A plain launch inherits your vendor environment. Changing the account or profile leaves the current directory and named conversation unchanged.

## Prepare a separate work login

```bash
h-agent account prepare claude work
h-agent account login claude work
h-agent account status claude work
AGENT_ACCOUNT=work h-agent claude
```

Preparation creates a private directory if needed. You still sign in through the vendor and approve projects separately. Keep credentials out of profiles and command arguments.

| CLI | Where the `work` login lives | What the check tells you |
| --- | --- | --- |
| Claude Code | `~/.claude-work` | Vendor authentication status |
| Codex | `~/.codex-work` | Vendor login status |
| Grok Build | `~/.grok-work` | A readable, nonempty login file exists. It may have expired. |
| agy | Default account only | Vendor login status |

The same account name on two vendors means two independent logins. If a launch reports conflicting credentials, check whether you already supply a native configuration directory, API key or endpoint. Leave `AGENT_ACCOUNT` unset when managing those yourself.

## Define reusable settings

With `jq` installed, add the following entries to `~/.config/h-agent/profiles.json`. Merge them into your existing `profiles` object if you already have one. You can point `AGENT_PROFILE_FILE` at a separate file for testing.

```json
{
  "profiles": {
    "quick": {
      "effort": "low",
      "history_turns": 2,
      "history_age": "2h",
      "history_budget_bytes": 16384
    },
    "full": {
      "toolset": "full"
    }
  }
}
```

```bash
h-agent profile check
h-agent profile list
h-agent run claude --account work --profile quick "Summarize the last change."
AGENT_PROFILE=full h-agent codex
```

`quick` sets recall limits when a history source is present. It does not create a session by itself. `full` restores the earlier tool defaults. On Claude this includes Bash, Read, Write, Edit, Glob and Grep. Approval settings remain separate.

## Override a single run

```bash
h-agent run codex --profile quick --effort medium "What test would cover this change?"
```

Here `medium` overrides the profile's `low` for one question. For `run`, explicit tuning flags take priority over environment variables, then profile and vendor preferences. By default h-agent requests high effort and leaves model choice to the vendor. `AGENT_EFFORT=''` delegates effort to the CLI. Model support varies.

For an interactive launch, choose an h-agent profile with `AGENT_PROFILE`. A native `h-agent codex --profile …` goes to Codex. For a [local endpoint](https://github.com/h-network/h-agent/wiki/Local-inference), use the model served by that endpoint and omit account and model overrides.

[See model preference lists, precedence and MCP selection](https://github.com/h-network/h-agent/blob/main/docs/accounts-and-profiles.md).
