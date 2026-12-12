# 05 - System Documentation

> Demo built on sample data. Sample HVAC Co is fictional. Identifiers, URLs and keys are intentionally left out of this file.

## 1. Architecture

```
Google Sheet (Leads) --> n8n, Entry A (every 5 min) --> Retell: start call
                                                             |
                                                       call is made
                                                             |
Retell: call_analyzed webhook --> n8n, Entry B --> Call Log, Leads status, Block List, owner email
```

One n8n workflow holds both entry points and the error path. It was kept as one workflow because both halves share the same Google Sheet and the same rules, and there was no technical reason to split.

## 2. Tools and who owns what

| Tool | Purpose | Owner of the account |
|---|---|---|
| n8n (self-hosted) | Runs the workflow | Client (builder as collaborator) |
| Retell AI | Voice assistant, call analysis | Client |
| Google Sheets | Leads, Call Log, Block List | Client's automation Google account |
| Gmail | Owner alerts | Client's automation Google account |
| Telephony number (Twilio or Retell) | Outbound caller ID | Client |

## 3. Data structure

**Leads:** lead_id, lead_name, business_name, phone, enquiry, source, consent_noted (Yes or No), status, last_call_at
**Call Log:** logged_at, call_id, lead_id, lead_name, phone, outcome, disconnection_reason, summary, next_step, duration_seconds
**Block List:** phone, date_added, reason, source_call_id
**Statuses:** New, Queued, Called, Callback requested, Do not call, Failed

## 4. Entry A - Start calls (the whole workflow has 26 nodes)

| Step | Node | What it does |
|---|---|---|
| 1 | Check for New Leads Every 5 Minutes | Schedule trigger |
| 2 | Read New Leads | Reads Leads rows where status is New |
| 3 | Read Block List | Reads the block list once per run |
| 4 | Decide Lead Action | Code step. Order of checks: valid E.164 phone, consent_noted = Yes, not blocked, inside calling hours (Mon to Fri, 9 to 18, Australia/Sydney). Results: call, skip_invalid, skip_consent, skip_blocked, wait_hours |
| 5 | Ready to Call? | Routes call versus skip |
| 6 | Start Retell Call | HTTP request to Retell's create-phone-call endpoint with the agent, the lead's name, enquiry and source, and the lead_id as metadata |
| 7 | Mark Lead Queued | Sets status Queued and last_call_at |
| 8 | Mark Lead Failed, Alert: Call Could Not Start | If the call cannot start: status Failed and an email to the owner |
| 9 | Skip Needs a Status Update?, Prepare Skip Record, Mark Lead Skipped, Log Skip in Call Log | For skips other than "wait for hours": blocked leads become Do not call, other skips become Failed, and a "Skipped" row with the reason is added to the Call Log |

## 5. Entry B - Process results

| Step | Node | What it does |
|---|---|---|
| 1 | Retell Call Webhook | Receives the voice platform's events (POST). Responds immediately |
| 2 | Is Call Analyzed? | Continues only for the call_analyzed event; call_started and call_ended are ignored |
| 3 | Skip Duplicate Calls | Remembers the last 200 call IDs and drops repeats, because the voice platform can resend events |
| 4 | Extract Call Fields | Builds one clean record: call_id, lead_id, name, phone, outcome, summary, callback time, duration, do-not-call flag, new status, alert flag |
| 5 | Add to Call Log | Appends the record |
| 6 | Call Linked to a Lead?, Update Lead Status | If a lead_id exists, sets the lead's status |
| 7 | Stop Request With a Phone Number?, Add to Block List | If the call was a stop request and a phone number is known, adds it to the Block List |
| 8 | Needs Owner Alert?, Alert Owner: Lead Needs Follow-up | Emails the owner for Interested, Callback requested and Safety concern |

**Status rule:** stop request gives Do not call. Callback requested gives Callback requested. A failed, busy, unanswered or invalid dial gives Failed. Everything else gives Called.

## 6. Error handling

| Case | Handling |
|---|---|
| Call cannot start | The node's error output marks the lead Failed and emails the owner |
| Any other run failure | An Error Trigger inside the same workflow emails the owner with the failed step and the error message (production runs) |
| Duplicate webhook delivery | Dropped by call_id |
| Webhook sent for the wrong event type | Ignored |
| Missing lead_id (for example a web test call) | Logged, lead update skipped |

## 7. AI logic

The voice assistant uses a single prompt with fixed sections: role, opening, hard rules, emergency rule, stop-and-remove rule, "how did you get my number", call flow, pricing rule and objection handling. It has a short business-facts knowledge base. After each call the platform returns a summary plus three custom fields: outcome (one of Interested, Callback requested, Not interested, Wrong person, Did not enquire, Do not call, Safety concern, No answer), callback_time and do_not_call.

## 8. Security notes

- API keys sit only inside the platform's credential store and are never written in a node, document or repository.
- The webhook address contains a long random segment. It has **no signature check**. Adding one is a known improvement (see section 10).
- Customer phone numbers are personal data. Limit who can open the Sheet.

## 9. Test results

Tested on sample data in December 2026:

| Test | Result |
|---|---|
| Agent follows the script with the lead's name, enquiry and source filled in | Passed (text chat and voice) |
| Stop request by voice: outcome Do not call, do_not_call true | Passed, logged |
| Emergency (gas smell) by voice: agent tells the caller to leave and call emergency services; owner email sent | Passed |
| Wrong person by voice | Passed, logged |
| Not interested by voice | Passed, logged |
| Callback request by voice: callback time captured, owner email sent | Passed |
| No answer (caller hung up early) | Passed, logged as No answer |
| Voice platform to workflow delivery of results | Passed after a configuration fix found during testing |
| Duplicate guard | New calls pass through. Dropping a real repeat has not been observed yet |

**Not tested:**
- Starting a call from the Sheet: it needs a real outbound phone number, which this demo does not have.
- Block List and lead-status updates from a live call: the web test calls carry no phone number or lead_id, so these steps were reviewed but not run on a live call.
- The calling-hours check on a live run.
- Webhook signature verification: not implemented.

## 10. Known limits and recommended next steps

1. Connect a real telephony number and run the phone-route tests with the owner's own verified number.
2. Add a webhook signature check.
3. Consider a "Skipped" status in the Leads sheet. Today, skipped leads are marked Failed with the reason in the Call Log.
4. Consider a "Wrong person" status for data clean-up.
5. Review calling, consent and recording-notice rules for each country where calls are made.
