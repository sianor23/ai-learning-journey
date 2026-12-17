# 🎯 Lead Checker (n8n)

My first workflow in [n8n](https://n8n.io). It qualifies a sales lead as **Hot** or **Cold** in two ways:

1. **Rule-based:** an `If` node checks whether the budget is over 1000 EUR.
2. **AI-based:** a `Basic LLM Chain` with **Google Gemini** reads the lead and returns a status, a reason and a suggested next step for the sales team.

```
                ┌→ [Budget > 1000?] ─true──→ [Hot Lead]
[Trigger] → [New Lead]                └false─→ [Cold Lead]
                └→ [AI Lead Analyzer] ← Gemini Chat Model
```

## What I learned
- n8n basics: workflows, triggers, nodes, items, `Edit Fields`, `If`, expressions such as `{{ $json.budget }}`, credentials
- Self-hosting n8n with Docker
- Prompt engineering. A lead like *Siemens AG* with an 800 EUR budget was rated **Hot** by the AI and **Cold** by the rule. After I added our business rules to the prompt (minimum deal size 1000 EUR), the AI followed them. Lesson: the AI only knows the business rules you write into the prompt.
- Debugging: an accidental loop, an empty `If` condition, a renamed field, and red (unresolved) expressions

## How to use
1. In n8n, create a new workflow.
2. Copy the content of [`lead-checker.json`](lead-checker.json) and paste it onto the canvas (Ctrl+V).
3. Add your own Google Gemini API credential, then click **Execute workflow**.

> No API keys are stored in this repository.

## Next steps
- [ ] Structured output (separate `status`, `reason` and `next_step` fields)
- [ ] Save the results to Google Sheets, as a simple CRM
- [ ] Read leads from a real form or email instead of test data
