# Dynamic Vision CRM · AI integrations
Connect your AI to Dynamic Vision CRM. This public repository contains setup guides, a short canonical skill, synthetic examples, and local review packages. **Version 0.15.0 · updated December 21, 2026.**

Your connection uses your own CRM permissions. This repository grants no access. What your AI can do, and the step-by-step guide it follows for each kind of work, come live from the CRM: ask “What's new, and what can my connection do?” (`get_whats_new`), and the AI reads the CRM's current guide before it starts (`get_skill`). Nothing about capabilities is copied here, so this hub does not need an update when the CRM changes.

New permissions are turned on in CRM **My Preferences → AI Connections → Edit permissions**, with no reconnect: use "Turn on everything my role allows" or tick the ones marked "New", then save and refresh your AI app.

## Get started

1. For ordinary **ChatGPT web/mobile**, follow [hosted onboarding and the repair prompt](docs/chatgpt-onboarding.md): **Plugins → Add → Create custom MCP server → Create as a plugin**, using the existing HTTPS endpoint and OAuth. If that route is missing or fails, stop with a short blocker; do not try another installation path. Complete your own sign-in and consent. Repository access does not install a connection or attach skills. Other clients: [setup guide](docs/platforms.md).
2. In CRM **My Preferences → AI Connections → Edit permissions**, enable the features you need, then refresh your AI client. For stale hosted ChatGPT tools use **plugin → Manage → Manage app → Refresh tools** ([exact steps](docs/platforms.md#refresh-the-hosted-chatgpt-tool-list)).
3. Ask: **“What’s new, and what can my connection do?”** The live `get_whats_new` tool reports available tools and permissions you can add.

When guiding teammates, give one plain-language action at a time and label inputs they need to copy. Sign-in and consent remain manual. [Copy-paste connection prompt](docs/chatgpt-onboarding.md#short-repository-reread-prompt).

See the [canonical skill](skills/dv-crm/SKILL.md) and [permissions and refresh](skills/dv-crm/references/permissions.md).

## Packages and checks

Install packages are not published here; the [canonical skill folder](skills/dv-crm) is the source. To build packages locally (portable skill zip, Claude Code plugin, Gemini CLI extension), run `python3 scripts/release.py`; they are written to `dist/<version>/`. Portable is skills-only; Claude Code and Gemini CLI packages use the existing MCP endpoint. Host setup, OAuth approval, and tool discovery are still required. Package installation/OAuth tests were not performed by this repo; hosted ChatGPT refresh and subsequent live reads were verified in a connected session.

```sh
python3 scripts/release.py
python3 scripts/check.py
python3 -m unittest discover -s tests
python3 scripts/audit_public.py
```

For official portable manifest schema validation, install requirements-dev.txt in a local virtual environment and run `scripts/check.py --schema`. If Claude Code is installed, run `claude plugin validate --strict dist/$(cat VERSION)/claude/dv-crm`.

[Release/update behavior](docs/releases.md) · [Changelog](CHANGELOG.md) · [Sources](docs/sources.md) · [Public audit](docs/verification.md).
