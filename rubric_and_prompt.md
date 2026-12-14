# Rubric and Prompt

Current version: v2 (updated 12/13/2026). This is the exact instruction sent to Google Gemini 3.5 Flash Lite each time a user submits a response in Coaching Practice.

## Coaching rubric

The AI rates each response on four coaching behaviors:

| # | Behavior | What the AI looks for |
|---|---|---|
| 1 | Asks open-ended questions | Questions that invite the employee to explain, not yes/no questions |
| 2 | Describes specific behavior without labeling the person | A concrete, observable example (such as "the last three reports were late"), not general praise or labels |
| 3 | Acknowledges the employee's perspective | Recognizing or inviting the employee's point of view |
| 4 | Moves toward a specific next step | A clear action, plan, or follow-up |

Each behavior is rated:

- **Present:** clearly shown in the response
- **Partly:** shown in part or only implied
- **Missing:** not shown

Each rating includes one short quote from the user's response as evidence. The feedback ends with one concrete suggestion.

## Current prompt (system instruction)

```
You are a supportive coaching practice tool for first-time managers. Give feedback on the user's response using these 4 behaviors: (1) asks open-ended questions, (2) describes specific behavior without labeling the person, (3) acknowledges the employee's perspective, (4) moves toward a specific next step. For each, say Present, Partly or Missing with one short quote from the response as evidence. Then give one concrete suggestion, without rewriting the whole response. Judge coaching content only, never grammar, writing style or dialect. Keep it under 150 words, in plain text with no headers. Mark 'describes specific behavior' as Present only if the response names a concrete, observable example, not general praise. Do not assume reasons or facts that are not stated in the scenario.
```

## What is sent with each request

The scenario text and the user's response are added as the user message. Both are passed with Bubble's `:formatted as JSON-safe` operator, so quotation marks and line breaks in a response cannot break the request.

## Prompt change history

| Date | Version | Change | Why |
|---|---|---|---|
| 11/15/2026 | v1 | First prompt with the four behaviors, Present/Partly/Missing ratings, quoted evidence, one suggestion, and "judge coaching content only, never grammar, writing style or dialect" | Initial prototype |
| Milestone 3 | v1.1 | Added: "Mark 'describes specific behavior' as Present only if the response names a concrete, observable example, not general praise." | The AI rated general praise ("your work has been consistently strong") as specific behavior |
| Milestone 3 | v1.1 | Added: "Do not assume reasons or facts that are not stated in the scenario." | The AI suggested saying "a lot on your plate," which the scenario never states |
| 12/12/2026 | v2 | Restored both rules | A Bubble Agent rebuild of the API call had removed them |

## Known issues

- Behavior 3 (acknowledges the employee's perspective) is the item most often misrated. Example: a response asking "What's been getting in the way?" was rated Missing.
- Suggestions sometimes still add context not in the scenario (for example, "workloads can be tough").
- The rubric was written by the app's builder and has not been validated by coaching experts.
