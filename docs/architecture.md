# Thin hub and update boundaries
Canonical skill + per-client setup/packages → existing authenticated MCP → caller-permitted tools. There is no new backend here.

The shipped get_whats_new read tool returns serverVersion, changes, yourTools, permissionsYouCanAdd, howToEnable and tips. Changes accept since date or sinceVersion; without either they cover the last 30 days. A tool can be unavailable because permission is unticked or the role is ineligible. Discover it at session start. get_skill returns the CRM's current workflow guide per topic, offered only for tools the connection can use.

Capabilities and workflows are served by the CRM (get_whats_new, get_skill), so the bundled skill holds only connection help and core rules and does not change when the CRM does. Imported skills/packages still need versioned redistribution, and new tool metadata can require host refresh. Grant approval, role eligibility, client discovery and package updates are distinct. No instant/silent rollout is promised.

The portable package is skills-only: enable it alongside the existing working hosted ChatGPT connection. Do not replace the cloud/mobile connection with a desktop-only raw MCP declaration. Claude/Gemini native packages point to the same endpoint; no persistent credentials are bundled.

This public repository contains setup documentation and synthetic examples only. It does not contain CRM backend source, databases, live payloads, account grants or internal history.
