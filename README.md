# Dynamic Vision CRM · AI integrations
Connect your AI to Dynamic Vision CRM and use the same short workflow across clients. This public repository contains setup guides, a canonical skill, synthetic examples, and local review packages. **Version 0.14.0 · updated December 3, 2026 (CRM AI server 1.30.1).**

Your connection uses your own CRM permissions. This repository grants no access. Current capabilities include event/task lookup and permitted writes, task edit requests and approvals, inventory availability, Needs Attention, schedules, staffing gaps and available crew, shift and crew/labor company changes, internal shift notes, food requirements (read only; the AI must get your yes before any order), shift groups (admins and managers create, change and delete; deleting asks first), equipment sources, production schedule (everyone reads; admins and managers add, change and remove rows), labor budget, clients, quote reading (profit for admins) draft quote building/editing/removal/restore, and (admins only for now) creating events for an existing client and venue. Activity history and card payment reads are admin-only. Card payment reads never pay or change anything; returned warnings come first. Finalize quotes yourself in the CRM; AI never activates, confirms, or sends them, and never sends crew invites. Task calendar invites (plain tasks) can be sent, updated or cancelled only after the AI shows who would get them and you say yes. A new event starts as Created and is never confirmed or sent to clients or crew. Previewed actions (removals including production schedule rows, approvals, over-allocation, time-off overrides, event creation) always show the preview and wait for your yes.

New permissions (equipment.write, schedule.write, labor.finance, equipment.read, events.create, production.write, events.days, cards.read, tasks.invite) are turned on in Edit permissions below, with no reconnect. Permissions are grouped; use "Turn on everything my role allows", look for the "New" badge or the "N more permissions available" note on a connection, and save. Ticking a Change permission also ticks the See it needs. The optional "See card payments" permission (cards.read) is in the Admin group beside activity.read; only admins can enable it. The optional "Send task invites" permission (tasks.invite) is in the Tasks group, for roles that manage tasks.

## Get started

1. For ordinary **ChatGPT web/mobile**, follow [hosted onboarding and the repair prompt](docs/chatgpt-onboarding.md): **Plugins → Add → Create custom MCP server → Create as a plugin**, using the existing HTTPS endpoint and OAuth. If that route is missing or fails, stop with a short blocker; do not try another installation path. Complete your own sign-in and consent. Repository access does not install a connection or attach skills. Other clients: [setup guide](docs/platforms.md).
2. In CRM **My Preferences → AI Connections → Edit permissions**, enable the features you need, then refresh your AI client. For stale hosted ChatGPT tools use **plugin → Manage → Manage app → Refresh tools** ([exact steps](docs/platforms.md#refresh-the-hosted-chatgpt-tool-list)).
3. Ask: **“What’s new, and what can my connection do?”** The live `get_whats_new` tool reports available tools and permissions you can add.

When guiding teammates, give one plain-language action at a time and label inputs they need to copy. Sign-in and consent remain manual. [Copy-paste connection prompt](docs/chatgpt-onboarding.md#short-repository-reread-prompt).

See the [role/tool matrix](skills/dv-crm/references/capabilities.md), [draft quote workflow](skills/dv-crm/references/quotes.md), [synthetic examples](skills/dv-crm/references/examples.md), and [canonical skill](skills/dv-crm/SKILL.md).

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
