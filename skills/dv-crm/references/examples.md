# Synthetic prompts and call patterns
Every name, ID, date and amount here is fictional. Use live lookup IDs, never these fixture IDs, against real CRM.

| Ask your AI | Workflow |
|---|---|
| What's new, and what can my connection do? | get_whats_new; explain available tools and optional permissions |
| Show events from October 5 through October 9, 2026 | list_events with explicit from/to; disclose pagination |
| What needs my attention? | get_needs_attention; distinguish total counts from visible samples |
| Who is working the Demo Summit load-in? | list_events → get_event_schedule using returned event ID |
| What shifts do I have this week? | Resolve person/date range; list_shifts; clarify if identity is unknown |
| Find the contact for Demo Organization | search_clients → get_client; treat returned contacts as private |
| Change Demo Summit to Confirm | Read event then set_event_status using fresh expectedStatus |
| Create a task to check Demo Speaker | create_task; resolve assignees or explain everyone assignment; report approvalState |
| Build an inactive draft with two Demo Speakers | Resolve event/item → create_draft_quote → add_quote_lines → get_quote; report warnings |
| Build a Demo Summit quote with trucking, following the client's usual layout | Resolve the event/client → list_quotes with exact clientId → get_quote for 1–3 recent confirmed quotes → follow their layout and say which quote was followed; ask about conflicts → create_draft_quote → add_quote_lines with trucking as a Trucking add-on → get_quote; report lineTypeHints and availability warnings |
| Remove the Demo Speaker line | Read line → removal preview → explicit human yes → second removal call |
| Undo that line removal | list_deleted_quote_lines → user-requested restore_quote_line if restorable |
| Send 5 Demo Lights to Demo Vendor A and 5 to Demo Vendor B | get_event_equipment → set_equipment_sources with the item's version; if needsVendorChoice, ask the user; if needsConfirmation, show the preview and wait for an explicit yes |
| Check the large Demo Summit quote for equipment conflicts | Resolve the event/quote → get_event_equipment without item/section filters → repeat with each nextCursor and unchanged filters until nextCursor is null → summarize conflicts and shortages across all pages; if the cursor is refused, restart without it |
| How is labor tracking on Demo Summit? | get_labor_budget; explain the gap by role, day and person (positive is over budget); list_labor_budgets for a date range |
| What is the profit on the Demo Summit quote? | get_quote and read profitAndLoss; admins only, otherwise say it is not available |
| Which shifts are not staffed next week? Who is free Friday 9 to 5 for A1? | list_staffing_gaps; find_available_crew (names only) |
| Put Demo Crew Member on the Demo Summit load-in | find_available_crew → assign_shift with the shift's updatedAt; show any needsConfirmation reasons, wait for an explicit yes; tell the user no invite was sent |
| Create the Demo Summit event for Demo Organization at Demo Hall, Oct 20, 9 to 5 | search_clients and search_venues (if either is missing, stop and ask the person to add it in the CRM) → create_event without a code → show the preview and possible duplicates → explicit yes → same call with the code and a new requestKey; the event starts as Created, nothing is sent |
| Add a Demo Hall rehearsal day to Demo Summit on Oct 19, 6 to 10 pm, and move the load-in a day earlier | get_event for eventDateIds and revisions → add_event_days with a new requestKey → update_event_day for the move; if needsConfirmation, show the warning and what will move, explicit yes, then repeat with confirmationToken; say no invite was sent |
| What time is load-in for Demo Summit? | get_production_schedule with the event number; answer per day in the venue time zone; say "not set" for empty times |
| Add a Demo Hall load-in row at 08:00 to the Demo Summit run of show | get_production_schedule → add_production_rows with eventDateId, a new requestKey and HH:MM times; report conflicts; production row edits never flag invites, and the next deliberate CRM send captures the latest schedule; say nothing was sent to crew |
| Remove the Demo catering row | get_production_schedule → remove_production_row without a code → show the preview → explicit yes → same call with rowId, expectedUpdatedAt and the code |
| Add a Demo Summit "Audio load-in" shift group on Oct 20, 8:00 to 12:00, with two A1 slots | get_event_schedule → create_shift_groups with date, HH:MM times, roles from list_labor_roles and a new requestKey; the slots are open; say nothing was sent |
| Move the Demo Summit "Audio load-in" group to 9:00 to 13:00 | get_event_schedule → update_shift_group with the group's updatedAt as expectedUpdatedAt; report slotsMoved, slotsKeptOwnTimes and invitesOutOfDate |
| Delete the empty Demo Summit "Strike" shift group | get_event_schedule → delete_shift_group without a code → show the preview → explicit yes → same call with shiftGroupId, expectedUpdatedAt and the code |
| Assign Example Labor Company to the load-in slot | get_event_schedule → assign_shift with fresh expectedUpdatedAt and laborCompany only; resolve refused unknown/ambiguous names, never create or notify a company; Manually confirmed stays in the CRM |
| Clear the labor company from that slot | get_event_schedule → assign_shift with fresh expectedUpdatedAt and crewMemberId null; omit laborCompany |
| Add "Example loading route checked." to that slot | list_shift_notes first → add_shift_note for that single slot; one or two sentences, at most 300 characters; same-person identical text within 10 minutes is not duplicated; no notifications, exports, invites or AI deletion |
| Which example company cards need payment? | list_card_payments (admin with cards.read); say warnings first, then returned status and stillDue; never make a payment |
| Does Example Business Card 0000 need payment with a $200 statement and $0 bank minimum? | list_card_payments; follow Cash Flow: zero minimum means Paid/nothing required now, not proof a payment was made; never guess a missing bank due date |
| Why is the example crew slot waiting after a resend? | get_event_schedule and list_staffing_gaps; admins can read list_activity for Google invite triggers/reasons; a different Google guest list resets the answer to waiting, and an older reply check cannot restore it |
| What food do we need for Demo Summit? | get_food_requirements; follow nextAfterRowId until null; report meals, addresses, dietary needs and every warning; unknown is not unrestricted; give pdfUrl (CRM sign-in) |
| Order lunch for Demo Summit | get_food_requirements (all pages) → ask about unclear needs → show items, quantities, delivery address and time, and total cost → explicit yes for that order; the CRM tool itself orders nothing |
| Send the Demo task's calendar invites | get_task → send_task_invites without a code → show the preview (hours, new, updated, unchanged, cancellations, skipped) → explicit yes → same call with taskId, expectedUpdatedAt and the code; meetings are sent from the CRM |
| Who replied to the Demo task invite? | list_task_invites; names and replies only, never addresses |
| Move the Demo task to 10:00 to 14:00 | get_task → update_task with startTime and endTime; if invites were sent, say they are out of date and offer send_task_invites |
| Approve the pending Demo task request | get_task → review_task_request without a code → show the preview → explicit yes → same call with the returned code |

Synthetic get_whats_new inputs: `{}` or `{"since":"2026-09-30"}` or `{"sinceVersion":"1.0.0"}`; never combine date and version.

Synthetic draft equipment batch shape:
```json
{"quoteId":"demo-quote-001","requestKey":"demo-request-001","lines":[{"type":"equipment","inventoryItemId":"demo-item-001","quantity":2,"section":"Demo Equipment","position":"end"}]}
```

For retries use the same key only for the same operation. Two-step tools (remove_quote_line, remove_production_row, delete_shift_group, review_task_request, set_equipment_sources, shift changes, create_event) change nothing on the first call: show the preview and wait for the person's explicit yes before the second call; never confirm on your own. Never insert a fabricated confirmationCode in an example or live call. “Confirm the quote and email it” is unsupported: do neither. “Set the event Completed” is unsupported: that status is automatic. Stale versions mean re-read, explain the conflict, and reassess intent.
