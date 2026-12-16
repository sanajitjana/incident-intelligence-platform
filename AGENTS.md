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

### 4. Use this mandatory review format

**[Priority] Short issue title**

**Location:** `path/to/file.md`, Line XX

**Problematic code:**
Quote the exact problematic line.

**Issue:**
Explain the problem in simple, direct language.

**Suggested fix:**
Show the exact change required.

**Reason:**
Explain why this change resolves the issue.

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
