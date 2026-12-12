# 01 - Discovery and ROI

> Demo built on sample data. Sample HVAC Co is a fictional business in a fictional "Sample Valley" region. Every number in this file is an illustrative assumption. In a real project, replace each one with the client's own figures.

## 1. Discovery questions (asked of the owner before any build)

1. Walk me through how you handle a new website enquiry today, step by step, from the moment it arrives.
2. How many enquiries arrive per week, and how long does one follow-up take (calling, retrying, writing notes)?
3. Who does the follow-up now, and what else are they responsible for?
4. What tools do you already use (enquiry form, spreadsheet, CRM, phone system)? Who owns those accounts?
5. Once this is automated, how will we know it worked? (speed of first contact, number of callbacks booked, staff time saved)
6. What happens if the system makes a mistake, for example calling someone who asked not to be called?
7. Who must approve the plan before we start, and who controls the budget?

## 2. Discovery summary (sample client, in their own words)

| What the owner said | What it means for the build |
|---|---|
| "Enquiries sit in our inbox until someone has a free hour." | First contact must happen within minutes, during business hours. |
| "Half the time we phone and get no answer, and nobody writes it down." | Every call result must be written to one log automatically. |
| "I don't want a robot arguing with people or quoting prices." | The assistant never quotes prices, never pushes, and stops when asked. |
| "If someone says stop, they must never get called again." | A block list that is checked before every call. |
| "If it hears a gas smell or an emergency, I need to know now." | Emergency calls trigger an immediate email to the owner. |

**Request:** an assistant that phones warm website enquiries, confirms the enquiry, asks two or three short questions, and passes interested people to the team. Staff only follow up on people who want a callback.

## 3. ROI calculation (illustrative, show the math)

Assumptions (all replaceable):

| Item | Assumed value |
|---|---|
| New website enquiries per week | 25 |
| Staff time per enquiry today (calls, retries, notes) | 8 minutes |
| Staff cost per hour | AUD 35 |
| Share of enquiries that need a human follow-up after the assistant's call | 30% |
| Staff time per human follow-up | 10 minutes |
| Average length of an assistant call | 1.5 minutes |
| Voice platform list price (USD, seen on Retell's pricing page in December 2026, verify before quoting) | USD 0.113 per minute |

**Today (manual):**
25 enquiries x 8 minutes = 200 minutes per week = 3.33 hours
3.33 hours x AUD 35 = AUD 116.67 per week
AUD 116.67 x 52 weeks = **AUD 6,067 per year**

**With the assistant (staff handle only warm callbacks):**
25 x 30% = 7.5 follow-ups per week
7.5 x 10 minutes = 75 minutes = 1.25 hours
1.25 hours x AUD 35 = AUD 43.75 per week
AUD 43.75 x 52 = **AUD 2,275 per year**

**Staff time value freed:** AUD 6,067 - AUD 2,275 = **AUD 3,792 per year**

**Running cost of calls (not converted from USD):**
25 calls x 1.5 minutes x USD 0.113 = USD 4.24 per week
USD 4.24 x 52 = **about USD 220 per year**

**Why there is no single net figure:** the staff time is in AUD and the call cost is in USD. Convert the call cost at the current exchange rate before comparing them, and add the platform and phone-number fees. This is an illustration of the method. It is not a result achieved by any client.

Costs not included above: the automation platform subscription, a phone number for real outbound calls, and the one-time build fee.

## 4. Success metrics

| Metric | How it is measured |
|---|---|
| Time to first contact | Minutes between a lead appearing in the sheet and its call entry in the Call Log |
| Staff time per enquiry | Weekly staff time on follow-ups, compared with the manual baseline above |
| Callbacks booked | Count of "Callback requested" outcomes per week |
| Zero calls to people who asked to stop | Block List checked against every call; any breach is a failure |
| Missed emergencies | Zero: every "Safety concern" produces an owner email |

## 5. Risk level

**Medium-high.** The system phones real people. The main risks are calling someone without consent, calling at the wrong hours, calling someone who asked to stop, and the assistant saying something wrong. Money is not handled. The safeguards are consent check, calling hours, block list, a fixed script with no prices, and owner alerts.

Legal note: rules for AI-assisted calls, consent, do-not-call lists and call recording differ by country and state. This document is not legal advice. The owner should check the rules where the calls are made before using real numbers.
