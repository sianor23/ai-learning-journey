# 🎯 Lead Checker (n8n + Google Gemini)

My first AI workflow in [n8n](https://n8n.io). An AI sales assistant qualifies each lead as **Hot** or **Cold**, explains why, and suggests the next step for the sales team. The workflow then sends the lead down the matching branch.

```
[Trigger] → [New Lead] → [Basic LLM Chain] → [AI says Hot?] ─true──→ [Hot Lead]
                           │          │                     └false─→ [Cold Lead]
                    [Gemini Model] [Structured Output Parser]
```

## How it works
1. **New Lead** (`Edit Fields`): test data with `name`, `company` and `budget`
2. **Basic LLM Chain** + **Google Gemini**, with two messages:
   - **System message:** the AI's role, our business rules and two examples (few-shot)
   - **User message:** only the lead data (`{{ $json.name }}`, `{{ $json.company }}`, `{{ $json.budget }}`)
3. **Structured Output Parser**: makes the AI answer with clean fields instead of free text:
   ```json
   { "status": "Hot Lead", "reason": "...", "next_step": "..." }
   ```
4. **AI says Hot?** (`If`): checks `{{ $json.output.status }}`, so the AI's decision picks the branch

## Evaluation
I tested the same prompt with different leads. Business rule: minimum deal size is 1000 EUR.

| Company | Budget | Old rule (`If` > 1000) | AI status | Notes |
|---|---|---|---|---|
| Siemens AG | 800 | Cold | Cold | ✅ Mentioned it is a large enterprise |
| Kiosk am Bahnhof | 5000 | Hot | Hot | ✅ |
| BMW Group | 200 | Cold | Cold | ⚠️ Did **not** mention it is a large enterprise (rule 3 skipped) |
| Startup GmbH | 1500 | Hot | Hot | ✅ |

**Findings (v1: everything in one user prompt)**
- The AI followed the main rule (status) in all 4 tests.
- A softer rule ("mention large enterprises") was followed only some of the time. You can't trust a single test run.
- Compared with a plain `If` rule, the AI adds a **reason** and a **next step**, so the sales team knows what to do.

### v2: system message + few-shot examples
I moved the role and rules into a **system message**, added two examples (Siemens / 800 → Cold, Bäckerei Müller / 2000 → Hot), and told the AI to start the reason with `"Large enterprise:"` for big companies.

| Company | Budget | AI status | "Large enterprise:" | Result |
|---|---|---|---|---|
| BMW Group | 200 | Cold | yes | ✅ fixed (v1 missed it) |
| Kiosk am Bahnhof | 5000 | Hot | no | ✅ |
| Mercedes-Benz | 3000 | Hot | yes | ✅ case not covered by the examples, so the AI generalized the pattern |

**3 / 3 correct.** One side effect: for cases close to an example, the AI copied the example's reason word for word. More varied examples would make the answers less repetitive.

## What I learned
- n8n basics: workflows, triggers, nodes, items, `Edit Fields`, `If`, expressions, credentials
- Self-hosting n8n with Docker
- **Prompt engineering:** without business rules, the AI rated *Siemens AG* with 800 EUR as **Hot**. With the rules written into the prompt, it rated it **Cold**.
- **Structured output** with an output parser, so later nodes can use single fields
- **Debugging:**
  - an accidental loop
  - an empty `If` condition
  - typos in a field name (`bugget`)
  - `[undefined]` in the prompt preview, which means the field name doesn't match (even an invisible extra space)
  - n8n reconnecting nodes on its own after I deleted one

## How to use
1. In n8n, create a new workflow.
2. Copy the content of [`lead-checker.json`](lead-checker.json) and paste it onto the canvas (Ctrl+V).
3. Add your own Google Gemini API credential, then click **Execute workflow**.

> No API keys are stored in this repository.

## Next steps
- [x] Structured output (separate `status`, `reason` and `next_step` fields)
- [x] Let the AI decision choose the branch
- [x] Improve the prompt so the AI reliably mentions large enterprises (system message, examples)
- [ ] Save the results to Google Sheets, as a simple CRM
- [ ] Read leads from a real form or email instead of test data
