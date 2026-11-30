# Appstrate plugins for Claude Code

Official [Claude Code](https://code.claude.com) plugin marketplace for [Appstrate](https://appstrate.dev).

Full documentation: **[docs.appstrate.com/using-appstrate/claude-code-plugin](https://docs.appstrate.com/using-appstrate/claude-code-plugin)**.

## `appstrate`: your organization in every Claude Code session

| What                                      | How it appears in Claude Code                                                        |
| ----------------------------------------- | ------------------------------------------------------------------------------------ |
| Skills of every space you are a member of | `/appstrate:<skill>`                                                                 |
| Agents you can run, from the MCP server   | `/mcp__plugin_appstrate_appstrate__run-<agent>`                                      |
| The organization's MCP server             | A server named `plugin:appstrate:appstrate`, reaching every space you hold a role in |

The plugin holds no files of its own. Its marketplace entry runs `appstrate code sync`, which writes the plugin from what your organization serves you, and Claude Code runs it again in the background once per session, installing a new version when something changed. The same run refreshes `~/.agents/skills/` for OpenAI Codex.

### Requirements

- Claude Code **2.1.229** or later (command-sourced plugins).
- The `appstrate` CLI, signed in with an organization pinned (`appstrate login` pins it when there is only one). Without the CLI on your `PATH`, the plugin runs it through `npx -y appstrate@latest`, which needs Node.js.

  ```sh
  npm install -g appstrate        # or: curl -fsSL https://get.appstrate.dev | bash
  appstrate login
  ```

### Install

```sh
claude plugin marketplace add appstrate/claude-plugins
claude plugin install appstrate@appstrate
```

Claude Code shows the exact command it will run and asks you to accept it once:

```sh
if command -v appstrate >/dev/null 2>&1; then exec appstrate code sync --target claude-plugin --target codex --print-path; else exec npx -y appstrate@latest code sync --target claude-plugin --target codex --print-path; fi
```

Then start a new session, open `/mcp`, select `plugin:appstrate:appstrate` and complete the browser login. The plugin carries no token; this login is separate from `appstrate login`.

On a machine where the CLI is not signed in yet, the install still succeeds with a single `/appstrate:setup` skill that says what is missing and how to fix it. After the fix, run `claude plugin update appstrate@appstrate` and start a new session.

Only published skill versions are synced: publish a version in Appstrate to ship a change.

### Update and troubleshoot

- To refresh now: `claude plugin update appstrate@appstrate`.
- When the last sync could not complete (lost login, no pinned organization, revoked access), the next session starts with a notice giving the command that fixes it. Ask Claude to run it, then `claude plugin update appstrate@appstrate` and a new session.
- When this marketplace changes the command it runs (as when `appstrate packages sync` became `appstrate code sync`), Claude Code stops the background runs until you accept the new one: update the CLI (`appstrate self-update`), then run `claude plugin update appstrate@appstrate` once.
- For the full error message, run `appstrate code sync --target claude-plugin` in a terminal.
- After `appstrate org switch`, run `claude plugin update appstrate@appstrate`, start a new session and check the endpoint in `/mcp`.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` disables the background refresh; updates then only happen through `claude plugin update`.
- Organizations that block command-sourced plugins (`disableCommandPluginSources`) can sync into `~/.claude/skills/` instead with `appstrate code sync --target claude-user`, from cron or `launchd`.

### Remove

`claude plugin uninstall appstrate@appstrate`. `appstrate logout` also puts the plugin back to its setup skill and removes the skills it synced for Codex and into `~/.claude/skills/`.

## License

Apache-2.0
