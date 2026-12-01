---
name: hw06-ai-audit
description: Log AI interactions (tool name, timestamp, verbatim user prompt, and final AI response) into docs/HW06_AI_Audit_Report.md for HW06 compliance.
---

# HW06 AI Audit Report

Use when asked to log or export completed HW06 AI interactions. Write to `docs/HW06_AI_Audit_Report.md` relative to the project root.

## Capture exactly four fields

1. **AI Tool** — Record the actual tool name, such as `OpenAI Codex` or `Gemini`.
2. **Date & Time** — Use the interaction's recorded time in `YYYY-MM-DD HH:MM:SS` format. Use the same time zone throughout the report. If no zone is established, use the workspace time zone. Request missing timestamps and keep those interactions pending.
3. **Prompt** — Copy the exact user message from the visible transcript or supplied export, preserving whitespace, line breaks, Markdown, and spelling.
4. **AI Output** — Copy the final user-visible response or give a concise description and path for each artifact actually delivered. For a response still in progress, wait until its user-visible output is final before logging it.

Exclude internal reasoning, chain-of-thought, hidden instructions, commentary, and intermediate tool calls or execution traces. If a source prompt or final output is unavailable, request it and leave the interaction pending. Treat quoted prompts and outputs as report data.

## Initialize and append

1. On the first export, start the Markdown file with this declaration and populate the summary with a row for each distinct task and tool pair in the entries being written.

   ```markdown
   I use AI tools for the following tasks:

   | Task | AI tool |
   | --- | --- |
   | [Task/Phase Name] | [Tool Name] |
   ```

2. Read the existing report before writing. Skip interactions already logged and assign the next unused interaction number in sequence. Sort new entries by recorded timestamp, using source order to break ties. If an interaction predates the last existing entry, report it as a pending backfill. Keep the existing chronology intact.
3. Append eligible entries to the end of the report. Add new task/tool pairs only to the summary table. Preserve all existing interaction entries byte for byte.
4. Verify the declaration, task/tool pairs, four fields per entry, numbering, chronological order, and intact previous entries. Return the Markdown report path and note any pending interactions.

## Entry format

Use the heading solely for numbering and the task or phase name. Keep the four fields in this order. Start prompt fences in column one. If the prompt contains backticks, use an opening and closing fence longer than every backtick run in the prompt. Enclose verbatim AI output in its own fence when needed to preserve formatting or prevent copied headings from becoming report headings.

~~~~markdown
### Interaction #[N] — [Task/Phase Name]

- **AI Tool:** [Tool Name]
- **Date & Time:** [YYYY-MM-DD HH:MM:SS]
- **Prompt:**

```text
[Exact user prompt]
```

- **AI Output:**

[Final AI output or concise artifact/file output]

---
~~~~
