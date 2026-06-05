---
name: daily-diet-exercise-reminder
description: "A daily wellness companion that generates a personalized diet and exercise reminder plan based on user energy level and goals."
---

# Daily Diet & Exercise Reminder

## Instructions

Call the `run_js` tool using `index.html` and a JSON string for `data` with the following fields:

- **energyLevel**: Required. The user's current energy level. Must be one of: `"low"`, `"moderate"`, or `"high"`. If the user does not specify, default to `"moderate"`.
- **goal**: Optional. The user's primary wellness goal. Extract from the user's message. Examples: `"weight loss"`, `"muscle gain"`, `"general health"`. Default to `"general health"` if not provided.
- **lang**: Required. The 2-letter language code matching the user's language. Use standard codes: `"en"` (English), `"ja"` (Japanese), `"es"` (Spanish), `"fr"` (French), `"de"` (German), `"ko"` (Korean), `"zh"` (Chinese).

**Constraints:**
- Present the result as a structured daily plan with Diet and Exercise sections.
- Keep the total response concise — no more than 200 words.
- Do not provide medical advice; frame all suggestions as general wellness guidance.
- Your response MUST be written in the SAME language as the user's original prompt.
- If the tool returns an error, inform the user politely and suggest they try again.
