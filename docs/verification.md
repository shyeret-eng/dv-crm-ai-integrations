# Verification and public audit · 0.15.0
Documentation reviewed on December 21, 2026 against CRM AI server 1.31.0. The hub was cut to setup only: the capability snapshot, workflow references and tool list were removed because get_whats_new and get_skill serve them live. No live business payloads were queried by this hub. The CRM owner reported the AI day note tools working live; get_skill was not yet tested live when this was written.

Release 0.15.0 passes local structural/link/package parity checks, reproducible ZIP/hash/path tests, unsupported-tool artifact checks and the public audit. Official portable JSON Schema validation and strict native Claude validation were recorded for the earlier package foundation, not rerun for this update. Package installation/OAuth and live write/removal/restore tests were not performed by this hub. A connected session verified hosted ChatGPT Refresh tools, read-only get_whats_new (server 1.3.1), and quote/client/schedule reads. This does not verify every generated client package.

Publication uses a clean initial history containing only sanitized integration guides, tool/scope metadata, synthetic examples, release tooling and the current packages. Earlier local originals/artifacts are preserved outside publication. No CRM backend source or private history is included.

The public gate checks every publication file, ZIP member and Git blob/commit/tag object, including unreachable objects, for credential formats, bearer/JWT/private keys, private IDs, local user paths and email records. A manual content review supplements the patterns for real customer/personnel/event/financial data and unrelated internal information. Git author uses the verified account's public no-reply identity. Scan rules themselves contain denylist text, not credentials or business records.

No sensitive content was found in the reviewed publication. This is a scoped audit of the published files/history, not a guarantee against every future contribution or unknown secret format. Run the gate and review changes before future publication. Public guides grant no CRM access.

The 0.3.1 update is scoped to hosted refresh guidance. Permission editing alone and a new chat did not refresh the stale registration; Manage → Manage app → Refresh tools did. Counts are a dated snapshot. No screenshot or live payload was copied.
