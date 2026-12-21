## 0.15.0 — 2026-12-21
- Cut the hub to setup only. Capabilities and workflow guides now come live from the CRM (server 1.31.0): get_whats_new for what a connection can do, get_skill for the guide to each kind of work. Removed the capability snapshot, the examples and quote workflow references, and the tool and role lists in config.
- The skill keeps connection help, the refresh steps and the core rules (read first, explicit yes on previews, never send or confirm on your own), and tells the AI to call get_skill before new work.
- No live business payloads queried.

## 0.14.0 — 2026-12-03
- Refresh the CRM AI server 1.29.4–1.30.1 snapshot: 59 tools and 20 scopes; role eligibility unchanged and no new permission.
- 1.30.0: add get_food_requirements (schedule.read): meals, delivery addresses, food notes, dietary needs, warnings and a PDF link behind CRM sign-in. It orders nothing; each order needs the person's explicit yes.
- 1.29.4: day moves ask only already contacted crew to reconfirm. 1.29.5: no duplicate WhatsApp replies in the activity log. 1.30.1: production schedule changes check reserved equipment only when they move the event's equipment dates.
- No live business payloads queried.

## 0.13.1 — 2026-11-26
- Refresh the supplied CRM AI server 1.29.2–1.29.3 snapshot: 58 tools, 20 scopes and role eligibility unchanged; no new tools. Server 1.29.1 was not released.
- 1.29.2: new quote versions and additional parts keep the source quote's section and line order; get_quote returns the saved line order inside each section, including General.
- 1.29.3: the CRM's new Equipment Schedule shows one item across events and can change several events' reservation dates at once with the same reservation rules, so equipment and availability reads keep their shape. Activity names the Equipment Schedule as the place of the change, and reservation-date entries show the quote's name instead of a short id. Reservation dates stay CRM-only.
- No production source or live business payloads queried.

## 0.13.0 — 2026-11-24
- Refresh the supplied CRM AI server 1.27.1–1.29.0 snapshot: 58 tools and 20 scopes. Add list_task_invites (tasks.read) and the optional tasks.invite scope ("Send task invites"; admin and manager_sensitive) with send_task_invites and cancel_task_invites.
- Document two-step task invite sending and cancelling (preview, explicit yes, confirmationCode), plain tasks only, names only, and invite hours on create_task/update_task; meeting and crew invites stay in the CRM.
- Note custom items always counting in quote cost, Ignore Rental controlling checked add-ons in the admin P&L, clearer Google reply entries in the activity log, and bookkeeping destination reviews in Needs Attention.
- Extend synthetic acceptance examples and metadata checks; regenerate matching packages. No production source or live business payloads queried.

# Changelog

## 0.12.0 — 2026-11-18
- Refresh the supplied CRM AI server 1.24.1–1.27.0 snapshot: 55 tools and 19 scopes. Add list_shift_notes, add_shift_note and optional admin-only cards.read/list_card_payments ("See card payments" in the Admin group).
- Document existing labor company assignment and clearing, matching/refusals, booking status and the CRM-only Manually confirmed tick; companies are never created or notified.
- Document slot-level internal notes, read-first guidance, length and duplicate safeguards, and no notifications, exports, invites or AI deletion.
- Explain read-only card payment status/stillDue rules and warnings-first reporting; no payment or change tools.
- Refresh significant-only invitation warnings, production schedule snapshots, reply syncing/waiting statuses, staffing gaps and Google invitation activity logging. Versions 1.26.2 and 1.26.4 add no AI tool fields or permissions.
- Extend synthetic acceptance examples and metadata checks; regenerate matching packages. No production source or live business payloads queried.

## 0.11.0 — 2026-11-06
- Refresh from the supplied CRM changelog for server 1.24.0: 52 tools and 18 scopes. New scope events.days for admin, manager and manager_sensitive.
- New tools add_event_days, update_event_day and remove_event_day change days on an existing event with the CRM's rules: read revisions from get_event, moves that shift crew need the person's yes and a confirmationToken, removal is always preview then confirmationCode, and copyRowsFrom duplicates a day's production rows.
- create_event can set eventType and projectManager; get_event and list_events show the project manager's name, and get_event days carry a revision.
- Update the scope and role tables, checks, synthetic examples and acceptance cases.

## 0.10.0 — 2026-11-05
- Refresh from the supplied CRM changelog for server 1.23.2–1.23.7: 49 tools, 17 scopes and role eligibility unchanged; no new tools.
- 1.23.2 and 1.23.7: get_event, get_event_schedule and get_production_schedule list days in the same date order as the CRM. Schedule Management shows same-date, same-venue lines as one day; reads keep them separate by eventDateId.
- 1.23.3: Dark Day joins the event day types. create_event accepts it; it is not a show day.
- 1.23.4: a day without timed production rows takes its start and end from its shift groups.
- 1.23.5 and 1.23.7: a Labor add-on is added to labor from role rows instead of replacing it, in quote totals, P&L and get_labor_budget, which shows a "Labor Add-ons" row.
- 1.23.6: maintenance only; no tool changes.

## 0.9.0 — 2026-10-26
- Refresh from the supplied CRM changelog for server 1.22.0–1.23.1: 49 tools, 17 scopes and role eligibility unchanged; no new tools.
- 1.22.0: quotes can have their own In-House reservation dates, set in the CRM. Items without their own dates follow the quote, including items moved from a vendor to In-House; get_event_equipment reservationDates identifies the layer (item, quote or event). Stock numbers in get_event_equipment, get_quote and get_inventory_availability, and shortage checks in set_equipment_sources, add_quote_lines and update_quote_line, use these dates, including other quotes' In-House dates.
- 1.22.1: remove_quote_line clears an item's own In-House reservation dates when its last line on the quote is removed; adding it back follows the quote's dates. restore_quote_line does not restore the old dates.
- 1.23.0: build quotes following 1–3 of the client's recent confirmed quotes; list_quotes and search_quote_lines support exact clientId filters. Services and pass-through costs use grouped add-on lines; custom lines are physical items only. Report advisory lineTypeHints from add_quote_lines or update_quote_line, say which quote was followed, and ask about conflicts.
- 1.23.1: get_event, get_event_schedule, get_production_schedule and list_shifts identify each day by type and id, including days sharing a date. create_event accepts Rehearsal, which is not a show day. Ambiguous create_shift_groups dates list each matching day's type and id so the person can choose eventDateId.

## 0.8.0 — 2026-10-23
- Refresh from the supplied CRM changelog for server 1.20.0–1.21.0: 49 tools, 17 scopes and role eligibility unchanged; no new tools.
- 1.20.0: equipment reservations support HH:MM times, a time zone and partial windows. Timed ranges are [start, end), missing times mean whole days, and same-day flips count once in inventory availability. Equipment reads show times and partials; source, quote-add and production-row checks use timed counting. Times and partial windows are edited only in the CRM.
- 1.20.1: partial windows match stock counting (clipped to the item window and capped at held In-House units); equipment shortages and source/quote-add/quote-update warnings count other reservations during partial windows.
- 1.21.0: get_event_equipment pages by whole item; follow nextCursor with unchanged filters until null before drawing conflict, shortage or whole-quote conclusions. Adds sections/itemIds filters, unmatchedSections, itemsOnly, itemsTotal/itemsReturned and reservationDates timeZoneVenue, reservedLines and partialsTotal; changed event, quote, filters or quote items require restarting without a cursor.

## 0.7.1 — 2026-10-22
- Refresh to production main, CRM AI server 1.19.1: 49 tools, 17 scopes (unchanged).
- Quote lines: the quote grid shows only about 15 characters of Purpose (Purpose also prints in full on the client PDF) and about 20 of Notes; the rest shows on hover. Purpose write limit is now 80 characters (Notes stays 1000). add_quote_lines and update_quote_line return textWarnings when written text runs past what the grid shows.

## 0.7.0 — 2026-10-21
- Refresh to production main, CRM AI server 1.19.0: 49 tools, 17 scopes (no new scope).
- Add shift groups (the named staffing blocks in Schedule Management, not Production Schedule rows), scope schedule.write (also needs schedule.read; admin, manager, manager_sensitive): create_shift_groups (1 to 20 groups per call, optional open role slots up to 100, a requestKey for safe retries, overnight when end is at or before start), update_shift_group (pass the group's updatedAt as expectedUpdatedAt; slots without their own times follow the new hours, slots with their own times keep them; crew overlaps are refused) and delete_shift_group (always two steps: preview, explicit yes, confirmation code; only groups with no assigned crew). Nothing is sent; invitesOutOfDate means resend the invite from the CRM.
- get_event_schedule shift groups now include updatedAt.
- add_production_rows: reusing a requestKey with only part of the earlier rows is now refused instead of treated as a retry.
- Tool counts per role: admin 49, manager 45, manager_sensitive 46, warehouse_manager 21, user 11.

## 0.6.0 — 2026-10-15
- Refresh to production main, CRM AI server 1.18.1: 46 tools, 17 scopes.
- Add the production schedule: get_production_schedule (events.read, every role) and add_production_rows, update_production_row, remove_production_row (new scope production.write; admin, manager, manager_sensitive; also needs events.read). Changes pass the row's updatedAt as expectedUpdatedAt, use HH:MM venue-time times and a requestKey for retries; equipment conflicts are refused; removal is always two steps (preview, explicit yes, confirmation code) and cannot be undone with the AI tools. Nothing is sent to crew; invitesOutOfDate means resend the invite from the CRM.
- 1.16.0: quote add-ons require one of six Event P&L groups; ignoring rental cost also excludes custom lines from quote cost.
- 1.17.0 and 1.17.1: equipment uses per-item reservation dates (last day inclusive, edited only in the CRM); a saved equipment plan holds no stock.
- 1.18.1: Needs Attention card counts skip duplicate charges from an old standalone card.
- Edit permissions is now grouped, with "Turn on everything my role allows", "New" badges and an "N more permissions available" note; ticking a Change permission also ticks the See it needs. Guidance updated.
- Update the role/tool matrix (production.write column), checks and synthetic examples.

## 0.5.3 — 2026-10-13
- Refresh to CRM AI server 1.15.2: Needs Attention card transaction counts now include charges the bank feed mislabels as a card payment. No new tools or scopes.

## 0.5.2 — 2026-10-13
- Stop publishing install packages: remove the old 0.3.x packages and point links to the canonical skill folder. Packages can still be built locally with scripts/release.py.

## 0.5.1 — 2026-10-13
- Refresh to production main, CRM AI server 1.15.1: 42 tools, 16 scopes (no new tools or scopes).
- Schedule writes check double booking across events: a different location at the same time is refused; the same location asks for a confirmation on assign_shift.
- get_event_equipment adds vendor logistics per section preset (sectionPresets): separate pickup and return details for a named group of sections.

## 0.5.0 — 2026-10-10
- Refresh to production main, CRM AI server 1.14.0: 42 tools, 16 scopes.
- Add create_event and search_venues (events.create; admins only for now). The client and venue must already exist; the AI never creates either and asks the person to add a missing one in the CRM.
- create_event is always two steps: preview with possible duplicates, the person's explicit yes, then confirmationCode and requestKey. The event starts as Created, is never confirmed, nothing is sent to clients or crew, bookkeeping gets the CRM's usual new-job alert, and one event can be created per person per hour.
- Document 1.12-1.13: invalid shift hours are refused; labor budget and quote actual labor use paid hours; Needs Attention card transactions follow each card's start date; dismissed Old Westbury requests leave attention; task requests notify reviewers in the Team app.
- Update the role/tool matrix, permissions, synthetic example and release checks.

## 0.4.0 — 2026-10-07
- Refresh to production main, CRM AI server 1.11.0: 40 tools, 15 scopes.
- Add request_task_edit and review_task_request (approvers only; preview, explicit yes, then confirmation code).
- Add get_event_equipment (equipment.read) and set_equipment_sources (equipment.write; vendor choice and over-allocation confirmation).
- Add get_labor_budget and list_labor_budgets (labor.finance); get_quote profitAndLoss (admins only); inventory broken/usable counts and unit weight.
- Add list_staffing_gaps, find_available_crew, and assign_shift, create_shifts, update_shift_times (schedule.write; invites are never sent).
- Document write limits per hour and enabling new permissions in Edit permissions without reconnecting.
- Update the role/tool matrix, workflows, synthetic examples and release checks.

## 0.3.4 — 2026-10-02
- Use the exact observed Create custom MCP server → Create as a plugin route; stop on absence/failure without alternate installation attempts.
- Preserve OAuth/default advanced settings and personal trusted-server consent.
- Record user-reported apparent setup success separately from unverified read/web/mobile checks.
- Identify the canonical standalone skill archive without claiming attachment to the hosted app.

## 0.3.3 — 2026-10-02
- Correct the first-time hosted path to the observed web Plugins → Add → Create MCP App flow.
- Keep official developer-mode setup as an account-dependent alternative, without requiring a missing toggle.
- Retain one-step guidance, own sign-in/consent, and recipient web/mobile verification gates.

## 0.3.2 — 2026-10-02
- Add hosted-first ChatGPT onboarding, actual tool-availability gates, direct web fallback, and a short repository reread prompt.
- Separate desktop-only client setup from the existing remote CRM server and HTTP loopback callback failure.
- Document supported UI fallback, independent installation/consent, and pending web/mobile acceptance checks.
- Add one-step plain-language teammate guidance and clearly labeled copy-paste inputs.
- Regenerate packages; no server, OAuth, plugin, or grant changes.

## 0.3.1 — 2026-10-01
- Document verified hosted ChatGPT plugin → Manage → Manage app → Refresh tools below App description.
- Distinguish metadata refresh from CRM permissions, OAuth reconnect and new chats.
- Record dated discovery/live read evidence without private screenshots, IDs or payloads.
- Regenerate consistent packages; keep Cursor steps unchanged.

## 0.3.0 — 2026-10-01
- Document shipped schedule/client/quote tools and live get_whats_new.
- Add inactive draft quote building/editing, signed 10-minute two-step line removal, and seven-day conditional restore.
- Refresh all 29 tools, 11 scopes and five role eligibility rows from production main.
- Prepare a public-safe initial source history and current release packages with synthetic examples only.
- Preserve host consent/refresh boundaries; no live grants, plugin edits or CRM writes performed.

Earlier local review candidates are superseded and excluded from the public repository.
