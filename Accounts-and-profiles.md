[Home](https://github.com/h-network/h-agent/wiki) / Accounts and profiles

| Choice | What changes | Example |
| --- | --- | --- |
| Account | The login and vendor configuration directory | `--account work` |
| Launch profile | Settings such as endpoint, model, tools and effort | `--profile review` |
| Session | The saved conversation | `--session ospf` |

**Changing accounts keeps the same named history.** Pick separate session names when two accounts should never receive each other’s messages.

## Prepare a separate work login

```bash
h-agent account list
h-agent account login codex work
h-agent account status codex work
h-agent account list codex
```

Codex uses a device code by default. Omit the account name on login for `default`. The unfiltered list groups accounts by provider. Listing accounts checks names only. For Grok, status checks for saved credentials. Grok verifies them at launch.

For a guided setup, run `h-agent setup claude`, `h-agent setup codex` or `h-agent setup grok`. Add one account name at a time. agy uses a single vendor-managed login. Keep credentials out of launch profiles. [Account storage and sign-in options](https://github.com/h-network/h-agent/blob/develop/docs/profiles.md#vendor-accounts)

## Define reusable settings

Use a fresh profile name. The example uses Bash’s noclobber option so an existing file stays intact. The directory follows `XDG_CONFIG_HOME` when you set it.

```bash
(
  umask 077
  set -C
  profiles="${XDG_CONFIG_HOME:-$HOME/.config}/h-agent/profiles"
  mkdir -p "$profiles" &&
    echo '{"effort":"medium","skip_permissions":false}' > "$profiles/review.json"
)
h-agent profile list
h-agent profile check review
```

Check the output for `review OK`. To choose a local model, [save the profile from a live probe](https://github.com/h-network/h-agent/wiki/Local-inference#save-a-profile).

## Override a single run

```bash
h-agent --profile review run codex --account work --session ospf "What change are we reviewing?"
```

Here `review` selects the launch settings, `work` selects your Codex login and `ospf` selects the transcript. Put `--profile` before `run` so h-agent handles it. To use the work login for an interactive session, run `AGENT_ACCOUNT=work h-agent codex`.

[Per-CLI preferences and precedence](https://github.com/h-network/h-agent/blob/develop/docs/profiles.md#preferences-by-cli) · [Named sessions](https://github.com/h-network/h-agent/wiki/Sessions-and-context)
