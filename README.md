# Coaching Practice (Prototype v1)

A scenario-practice tool that helps first-time managers rehearse coaching conversations. Built for IOP 563 (Fall 2026), Milestone 3. All people and situations are fictional.

## Preview link
https://coaching-practice.bubbleapps.io/version-test

This is Bubble's development (preview) version, verified to open in a private browser window on November 15, 2026. Create a test account with any email and a password you do not use elsewhere. Use fictional text only.

## How it works
1. Choose one of three fictional coaching situations (employee missing deadlines; new hire hesitant to speak up; strong performer seeking growth).
2. Type what you would say to the employee.
3. Receive AI rubric feedback: four coaching behaviors rated Present / Partly / Missing with a quoted example, plus one suggestion.
4. Answer two reflection questions.
5. Review or delete past sessions in your private history.

## Features
- Scenario picker (3 scenarios)
- Written response step
- AI rubric feedback (Google Gemini 3.5 Flash Lite) with a fallback message if the call fails
- Reflection questions
- Private session history with single-session delete and "Delete all my data"

## Data and privacy
- Stored per user: practice sessions (scenario, response text, AI feedback, two reflection answers, status, time).
- Access: each user sees only their own sessions. No admin or group view, so no aggregation in v1 (a future team view would show groups of 5 or more only).
- Deletion: users can delete one session or all of their data after a confirmation.
- Retention: no automatic expiry in v1. Test data will be purged manually after grading.
- Third party: response text is sent to Google's Gemini API to generate feedback.
- Secrets: the API key is stored as a Private value in Bubble's API Connector and used only from a backend workflow. No keys or private links are in this repository.
- Do not enter real names, health, disability, student, personnel or other restricted information.

## Known limits
- During testing, the AI feedback began returning "Feedback is unavailable right now." Bubble's free-plan workflow limit appears to be the cause (inferred, not confirmed).
- AI ratings were compared with the developer's on 3 responses (10 of 12 agreed); the AI sometimes rated general praise as a specific behavior and once produced a garbled word.
- n = 2 usability testers and 2 informal peer reviews.

## Repository contents
- README.md (this file)
- Screenshots (add)
- Rubric and scenario text (add)
