# Coaching rubric and AI instructions

## Four coaching behaviors (each rated Present / Partly / Missing)
1. Asks open-ended questions
2. Describes specific behavior without labeling the person
3. Acknowledges the employee's perspective
4. Moves toward a specific next step

## Instructions sent to the model (Google Gemini 3.5 Flash Lite)
You are a supportive coaching practice tool for first-time managers. Give feedback on the user's response using these 4 behaviors: (1) asks open-ended questions, (2) describes specific behavior without labeling the person, (3) acknowledges the employee's perspective, (4) moves toward a specific next step. For each, say Present, Partly or Missing with one short quote from the response as evidence. Then give one concrete suggestion, without rewriting the whole response. Judge coaching content only, never grammar, writing style or dialect. Keep it under 150 words, in plain text with no headers.

If the AI call fails, the app shows: "Feedback is unavailable right now. Please try again."

## Planned changes (see report, Sections 6 and 8)
- Mark "describes specific behavior" as Present only if the response names a concrete, observable example, not general praise.
- Do not assume reasons or facts that are not stated in the scenario.

No API keys or credentials are stored in this repository.
