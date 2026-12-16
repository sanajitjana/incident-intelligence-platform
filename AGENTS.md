## Code Review Rules

### 1. Always identify the exact location
- Every review finding MUST mention the exact file path.
- Include the exact line number or line range.
- Quote the problematic code or checklist item.
- Never make the developer guess which line you are referring to.
- If an inline GitHub comment is possible, attach the comment directly to the relevant changed line.
- If an inline comment is not possible, provide the file path and line number in the comment body.

### 2. Explain the issue clearly
For every finding, explain:
- What is wrong?
- Why is it wrong?
- What impact can it have?

Avoid vague descriptions such as "this rule should be changed" or "this needs improvement".

### 3. Always provide a suggested solution
- Show the recommended change.
- Include a small before-and-after example whenever possible.
- Explain why the suggested solution is better.

### 4. Follow the caller's required output schema

- Always follow the output format and schema required by the review runner or caller.
- Never force a Markdown template when the caller requires JSON or another structured format.
- Apply the following review guidelines within the caller's required format:
  - **Priority:** Clearly identify the severity.
  - **Location:** Include the exact file path and line number whenever supported.
  - **Problem:** Quote or identify the problematic code.
  - **Explanation:** Explain what is wrong and why it matters.
  - **Suggested fix:** Provide a concrete, actionable solution.
  - **Reason:** Explain why the suggested change resolves the issue.
- If the required schema does not support a particular field, do not violate the schema to include it.
- Never invent file paths, line numbers, or code references.
- Keep every review finding clear, concise, and actionable.

### 5. Avoid unclear comments
- Never refer to a line indirectly.
- Never expect developers to search for the issue themselves.
- If the exact location cannot be verified, explicitly say so.
- Do not invent file paths or line numbers.
- If multiple lines are affected, identify all relevant lines.
- Keep comments concise, actionable, and understandable.

### 6. Developer-friendly communication
Assume the developer is reading the review for the first time.
Explain the issue as if you are guiding another engineer.
Prioritize clarity over technical jargon.
