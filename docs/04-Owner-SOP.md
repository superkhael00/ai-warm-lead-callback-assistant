# 04 - Owner SOP: AI Warm-Lead Callback Assistant

> Demo built on sample data. Sample HVAC Co is fictional. This guide is written for a non-technical owner or office staff member.

## What the system does, in one paragraph
New enquiries that you have permission to call are picked up from your Google Sheet. During your calling hours, an AI assistant phones each person, confirms their enquiry and offers a callback from your team. After every call, the result is written to the Call Log. You get an email when someone is interested, wants a callback, or mentions a safety problem.

## Your daily routine (5 minutes)
1. Open the Google Sheet "AI Warm-Lead Callback Assistant".
2. Open the **Call Log** tab. Read the new rows. The **summary** column says what happened in plain words.
3. Open your inbox. Act on any alert emails first.
4. For each lead whose status is **Callback requested**, call them back at the time shown in the **next_step** column.
5. Check the **Leads** tab for any lead marked **Failed**. See "When something looks wrong" below.

## What each status means

| Status | Meaning | What you do |
|---|---|---|
| New | Waiting to be called | Nothing |
| Queued | A call has been started | Nothing |
| Called | The call finished | Read the Call Log summary |
| Callback requested | The person wants a call from your team | Call them back |
| Do not call | The person asked not to be called, or the number is blocked | Never call them again |
| Failed | The system could not call this lead (bad number, no consent noted, or a technical problem) | Fix the lead details and set status back to New, or follow up by hand |

## What each outcome in the Call Log means

| Outcome | Meaning | Email to you? |
|---|---|---|
| Interested | The person wants to move forward | Yes |
| Callback requested | The person asked for a callback | Yes |
| Safety concern | The person mentioned gas smell, smoke or a similar danger | Yes, act immediately |
| Not interested | The person said no | No |
| Wrong person | The number belongs to someone else | No |
| Do not call | The person asked not to be called again | No |
| No answer | The person did not engage | No |

## Adding a lead
1. Open the **Leads** tab. Add a new row at the bottom.
2. Fill in every column. **phone** must start with a plus sign and the country code, for example +61400000000, with no spaces.
3. In **consent_noted**, type **Yes** only if the person gave permission to be contacted (for example, they submitted your enquiry form). Leave it as No if you are unsure.
4. Set **status** to **New**.

The system checks new leads every 5 minutes. It calls only Monday to Friday, 9am to 6pm in your business time zone.

## Stopping someone from being called
Add their phone number as a new row in the **Block List** tab (phone, date, reason). The system checks this list before every call.

## How to pause the whole system
1. Sign in to n8n and open the workflow "AI Warm-Lead Callback Assistant".
2. Use the **Active** switch at the top right to turn it off.
3. Confirm it shows **Inactive**. No new calls will start and results will no longer be recorded.
4. To restart, switch it back to Active.

## When something looks wrong

| What you see | What to do |
|---|---|
| An email titled "Call could not start" | Check the Retell account has credit and the phone number is still valid. Then set the lead status back to New. |
| An email titled "Workflow error" | Forward it to your support contact. It shows the failed step. |
| A lead stays Queued for a long time | Open the Call History in Retell. If the call is there, the result may be delayed. If not, set the lead back to New. |
| The same result appears twice in the Call Log | Tell your support contact. The system is built to drop repeats. |
| The assistant said something wrong on a call | Pause the system, copy the Call ID from the Call Log and send it to your support contact. |

## Rules to keep
- Only add leads who have given permission to be contacted.
- Check the calling, consent and recording rules for where you operate. This guide is not legal advice.
- Never share the keys or passwords of the connected tools in chat or email.
