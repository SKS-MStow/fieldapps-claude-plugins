# SKS Field Apps — Claude plugin marketplace

One-click(ish) access to SKS Field Apps from Claude. The **fieldapps** plugin
connects the Dashboard, Quotes, Commissioning and Ideas Board MCP suites and
teaches Claude how to use them.

This repo contains **no credentials and grants no access**. Connecting always
requires signing in with your own Field Apps account; every request runs with
your normal app permissions, and MCP access can be revoked per user by an
administrator at any time.

## Install (everyone)

1. In Claude (web, desktop or Cowork), open **Customize** in the left sidebar.
2. Go to the **Plugins** tab → **+** → **Add marketplace**.
3. Enter `SKS-MStow/fieldapps-claude-plugins` and confirm.
4. Click **Install** on **fieldapps**.
5. The first time Claude uses a Field Apps tool you'll be asked to
   **Connect** — sign in with your Field Apps username and password, then
   click **Allow access** on the consent screen.

That's it. If sign-in works but you get *"MCP access is not enabled for this
account"*, ask your Field Apps administrator to tick **MCP** on your user.

## Install (Team/Enterprise owners)

Add this repo once under **Organization settings → Plugins → Add plugin →
GitHub** (`SKS-MStow/fieldapps-claude-plugins`) and the plugin appears for
every member — each person still signs in as themselves.

## What's inside

| Path | Purpose |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace manifest Claude reads |
| `plugins/fieldapps/.mcp.json` | The four MCP connector endpoints (production) |
| `plugins/fieldapps/skills/` | Usage guidance loaded alongside the tools |

## Updating

Edit, bump `version` in `plugins/fieldapps/.claude-plugin/plugin.json`, and
merge to `main` via a pull request — Claude syncs marketplaces on merged PRs
that include a version bump (direct pushes don't trigger a sync).

## Related

- MCP server: [fieldapps-MCP](https://github.com/SKS-MStow/fieldapps-MCP)
- OAuth/permissions: field-api (`/oauth/*`, per-user `mcp_enabled` gate)
