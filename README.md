# Coaching Practice

A practice tool for first-time managers. You read a fictional coaching situation, write what you would say to the employee, get AI feedback on four coaching behaviors, and reflect on what you would do differently.

**Live app (no login needed):** https://coaching-practice.bubbleapps.io/version-test
Click **Start practicing** to use the app as a guest.

Built by Emily Uribe for IOP 563 (Fall 2026), Milestone 4. Last updated 12/13/2026.

---

## Intended use

- **For:** low-stakes practice of coaching conversations by new managers.
- **Not for:** hiring, promotion, performance ratings, or any decision about a real person. AI feedback must never be the only basis for an employment decision.
- **Data:** use fictional situations only. Do not type real names, company details, or other identifying information.

## How to use it

1. Open the live app link and click **Start practicing**. A temporary guest account is created for you automatically. No email or password is needed.
2. **Step 1 – Read:** choose one of three fictional scenarios.
3. **Step 2 – Write:** type what you would say to the employee and click **Submit response**. Feedback can take up to 30 seconds.
4. **Step 3 – Learn:** read the AI feedback. Each of four behaviors is rated Present, Partly, or Missing, with a quote from your response, followed by one suggestion.
5. **Step 4 – Reflect:** answer "What did you do well?" and "What would you do differently next time?"
6. **View my sessions:** reopen or delete one session, or delete all your data. Both delete options ask you to confirm.

If feedback fails, you will see "Feedback is unavailable right now" with a **Try again** button (up to 3 tries). You can always continue to the reflection step.

## How it works

| Part | Details |
|---|---|
| Platform | Bubble (no-code), Free plan, development version |
| Processing | The Submit workflow sends the scenario and response to the Google Gemini API (Gemini 3.5 Flash Lite) through Bubble's API Connector, then saves the feedback |
| Data store | Bubble database: Practice session (scenario, response, feedback, reflections, step, time, retry count, owner) and User (account or guest, marked `is_guest`) |
| Access | Accounts are optional; guests get a silent guest account. Users can only see their own sessions. Bubble's Data API is off. No admin view |
| Secrets | The Gemini API key is stored in Bubble as a **Private** header and never reaches the browser. **No keys or passwords are in this repository** |
| Logging | Bubble Server logs and App Metrics; Google AI Studio usage page |

Because the app is built in Bubble, this repository holds documentation, not source code.

## Privacy

- Stored: only what users type into the fictional practice flow.
- Sent to Google: the scenario and response text, to generate feedback.
- Guest sessions are temporary and saved in that browser only. They are lost if cookies are cleared and do not carry over if a guest signs up.
- Users can delete one session or all of their data at any time.
- Test data and guest accounts will be deleted after the course ends.

## Known limits

- Bubble's Free plan caps backend workflows (which is why feedback runs in the page workflow) and allows 200 database records.
- The AI sometimes misrates "acknowledges the employee's perspective" and occasionally adds details that are not in the scenario.
- Testing so far uses small samples and one AI model.

## Runbook

| Problem | Check | Fix |
|---|---|---|
| "Feedback is unavailable" | Bubble → Logs → Server logs, search "Gemini" | Workflow limit: wait for reset. 400 error: check JSON formatting. 401/403: replace the API key |
| A guest is sent to the sign-in page | The Start practicing workflow | Restore the guest sign-up step and remove any login-only redirect |
| Database near 200 records | Data tab → Users with `is_guest = yes`, old sessions | Delete old guest accounts and test sessions |
| API key may be exposed | Screenshots, documents, this repository | Delete the key in Google AI Studio, create a new one, and paste it into the Private header |

## Change log

| Date | Version | Change |
|---|---|---|
| 11/15/2026 | v1 | Prototype: scenario picker, written response, AI feedback, reflection, private history with delete |
| 12/12/2026 | v1.1 | API key moved to a Private header and replaced; duplicate API calls removed; prompt rules restored |
| 12/13/2026 | v2 | Found the cause of feedback failures in Server logs (free-plan workflow limit) and moved the Gemini call to the Submit workflow; JSON-safe formatting; guest access with no login; loading note, Try again, and 3-try cap |

## Model card (short)

- **Model:** Google Gemini 3.5 Flash Lite via the Gemini API.
- **Instructions:** judge coaching content only, never grammar, writing style, or dialect. Mark "specific behavior" Present only for a concrete, observable example. Do not assume facts that are not in the scenario.
- **Known issues:** see Known limits.
- **Safeguards:** clear failure messages, retry cap, continue without feedback, private sessions, stop rules (see the Milestone 4 document).
