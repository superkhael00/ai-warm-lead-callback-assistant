# 03 - Pre-build Access Checklist and Build Plan

> Demo built on sample data. Sample HVAC Co is fictional.

## A. Access checklist (before any build starts)

| # | Item | Notes |
|---|---|---|
| 1 | A dedicated Google account for automations | Not the client's personal login. Used for the Sheet and for sending alert emails. |
| 2 | Automation platform account (n8n) owned by the client | Builder added as admin or collaborator. |
| 3 | Voice platform account (Retell) owned by the client | Billing on the client's card. |
| 4 | Phone number for outbound calls | Needed for real calls. Retell-purchased numbers only call the US. Calls to other countries need a number from a telephony provider such as Twilio connected to Retell. |
| 5 | Business facts | Services, service area, opening hours, how a quote is prepared, who calls back. |
| 6 | Sample data | At least 10 sample leads (real and dummy) with exact columns, including some invalid phone numbers and one without consent. |
| 7 | API keys | Never sent in chat. The client pastes keys into the platform themselves, or uses a password manager. |
| 8 | One communication channel | One group chat or one email thread. |
| 9 | One approver | One person who signs off at each checkpoint. |
| 10 | Local call rules | The client confirms the legal basis for calling each lead and the rules for call recording. |

## B. Build plan

Order: Business Problem, Requirements, Process Map, Architecture, Tools, Data Structure, Workflow, AI Logic, Error Handling, Testing, Documentation, Business Impact.

### Phase 1 - Data and rules
- **Objective:** a Google Sheet that holds leads, results and the block list.
- **Steps:** create tabs Leads, Call Log, Block List. Leads columns: lead_id, lead_name, business_name, phone, enquiry, source, consent_noted, status, last_call_at. Call Log columns: logged_at, call_id, lead_id, lead_name, phone, outcome, disconnection_reason, summary, next_step, duration_seconds. Block List columns: phone, date_added, reason, source_call_id. Statuses: New, Queued, Called, Callback requested, Do not call, Failed.
- **Expected result:** the sheet opens with sample rows.
- **Test:** the automation account can list and read the sheet.
- **Next step:** Phase 2.

### Phase 2 - The AI assistant
- **Objective:** an assistant that follows a safe script.
- **Steps:** write the script with a fixed opening, hard rules (never claim to be a person, never quote prices, never pressure), an emergency rule, a stop-request rule and an "how did you get my number" answer. Attach the business-facts knowledge base. Add post-call fields: outcome, callback_time, do_not_call.
- **Expected result:** a published agent that returns the three fields after each call.
- **Test:** web test calls for stop request, emergency, wrong person, not interested, callback and no answer.
- **Next step:** Phase 3.

### Phase 3 - One workflow, two entry points
- **Objective:** one n8n workflow that starts calls and processes results.
- **Steps:**
  - Entry A: every 5 minutes read leads with status New. Check phone format, consent, block list and calling hours. Start a call or record why it was skipped.
  - Entry B: a webhook receives the finished-call result, drops repeats, logs it, updates the lead, adds stop requests to the block list and emails the owner when needed.
  - Error path: any failed run emails the owner.
- **Expected result:** both entry points visible in one workflow.
- **Test:** run Entry B with a sample payload, then with real web calls.
- **Next step:** mid-build demo checkpoint.

### Mid-build demo checkpoint
Show the owner: a finished web call, the new row in the Call Log, and the alert email. Ask for approval of the script wording before real numbers are added.

### Phase 4 - Real phone route (only when ready)
- **Objective:** real outbound calls.
- **Steps:** connect a phone number to Retell, set the number in the "Start Retell Call" step, put the owner's own verified number on a test lead.
- **Test:** one real call to the owner. Then stop-request, no-answer and out-of-hours checks.
- **Expected result:** a call starts only for a lead with a valid number, consent and permitted hours.

### Phase 5 - Handover
Owner guide, system documentation, handover session, completion report.

## C. Progress update template

```
Update for [date]
Done: [what is finished and tested]
Next: [what I am working on next]
Needed from you: [access, answers or approvals, with a due date]
```

## D. Error handling summary

| Situation | What the system does |
|---|---|
| Phone number is not valid | Lead marked Failed, skip logged |
| No consent noted | Lead marked Failed, skip logged |
| Number on Block List | Lead marked Do not call, skip logged |
| Outside calling hours | Nothing changes, the lead is checked again in 5 minutes |
| Call cannot start | Lead marked Failed, owner emailed |
| Same result sent twice by the voice platform | The second copy is dropped |
| Any run fails | Owner emailed with the failed step |
