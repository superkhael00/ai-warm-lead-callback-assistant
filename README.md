# AI Warm-Lead Callback Assistant

**Demo built on sample data.** Sample HVAC Co is a fictional business. Every number is an illustrative assumption, and no real client used this system.

An n8n automation that reads new leads from a Google Sheet, checks phone format, consent, a block list and calling hours, then has a Retell AI voice assistant phone them. Results are logged, stop requests go on a block list, and the owner is emailed for interested people, callback requests and safety concerns.

## Try it
Open `index.html` in a browser. Play the owner in the interactive demo. It is a browser simulation with fictional data. It never calls anyone and never sends email.

## What is in this repository

| Path | Contents |
|---|---|
| `index.html` | Case study page with the interactive demo |
| `docs/01-Discovery-and-ROI.md` | Discovery questions, summary, ROI math (illustrative) |
| `docs/02-Proposal-and-Agreement-Outline.md` | Plain-language proposal and agreement clauses |
| `docs/03-Access-Checklist-and-Build-Plan.md` | Access checklist and phased build plan |
| `docs/04-Owner-SOP.md` | Owner guide for non-technical staff |
| `docs/05-System-Documentation.md` | Architecture, nodes, data, errors, tests |
| `docs/06-Handover-and-Completion-Report.md` | Handover agenda and completion report template |
| `docs/07-GitHub-Publish-Steps.md` | How to publish this on GitHub Pages |
| `docs/08-Upwork-and-LinkedIn-Steps.md` | Portfolio entry and post |
| `workflows/` | Place a credential-free n8n export here for reference |
| `screenshots/` | Place sanitized screenshots here |

## Tested and not tested
Tested with web calls on sample data: script behaviour, stop request, emergency, wrong person, not interested, no answer, callback, and delivery of results to the Call Log.

Not tested: starting a call from the Sheet (needs a real outbound phone number), Block List and lead-status updates from a live call, and the dropping of a real repeated result. See `docs/05-System-Documentation.md`, section 9.

## Notes
- Calling, consent, do-not-call and recording rules differ by country. This is not legal advice.
- No keys, passwords, personal phone numbers or private links are included.
