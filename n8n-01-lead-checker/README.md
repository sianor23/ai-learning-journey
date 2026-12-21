# 🎯 Lead Checker (n8n + Google Gemini)

My first AI workflow in [n8n](https://n8n.io). An AI sales assistant qualifies each lead as **Hot** or **Cold**, explains why, and suggests the next step for the sales team. Leads come in through a **web form**, every result is saved to **Google Sheets** (a simple CRM), and the workflow sends the lead down the matching branch. It runs on its own: no manual clicks.

```
                                                         ┌→ [AI says Hot?] ─true──→ [Hot Lead]
[Form: Name/Company/Budget] → [New Lead] → [Basic LLM Chain] ─┤                 └false─→ [Cold Lead]
                                             │          │     └→ [Google Sheets: append row]  (CRM)
                                      [Gemini Model] [Structured Output Parser]
```

## Versions
| Version | What changed |
|---|---|
| v1 | Fixed rule: `If budget > 1000` |
| v2 | Google Gemini + structured output; system message + few-shot examples; the AI decision picks the branch |
| v3 | Every lead is saved to Google Sheets (Date, Name, Company, Budget, Status, Reason, Next step) |
| v4 | **n8n Form Trigger** replaces test data; workflow **published**, so the production form URL runs it with no manual step |
| **v4.1** | Required form fields + privacy note in the form (GDPR transparency) |

## The CRM sheet (v3)
Every run adds one row, written by the workflow:

![Google Sheets CRM filled by the workflow](crm-sheet.png)

## How it works
1. **On form submission** (`n8n Form Trigger`): a public form with Name, Company and Budget (number)
   - Test URL (`/form-test/…`): works only while the editor is listening
   - Production URL (`/form/…`): always on once the workflow is published
2. **New Lead** (`Edit Fields`): **normalizes** the form data (`{{ $json.Name }}` → `name`), so the rest of the workflow doesn't depend on the input source
3. **Basic LLM Chain** + **Google Gemini**, with two messages:
   - **System message:** the AI's role, our business rules and two examples (few-shot)
   - **User message:** only the lead data (`{{ $json.name }}`, `{{ $json.company }}`, `{{ $json.budget }}`)
4. **Structured Output Parser**: makes the AI answer with clean fields instead of free text:
   ```json
   { "status": "Hot Lead", "reason": "...", "next_step": "..." }
   ```
5. **AI says Hot?** (`If`): checks `{{ $json.output.status }}`, so the AI's decision picks the branch
6. **Google Sheets – Append row** (runs in parallel with step 4): writes one row per lead
   - The AI fields come from the previous node: `{{ $json.output.status }}`
   - The lead data comes from an earlier node: `{{ $('New Lead').item.json.company }}`
   - Timestamp: `{{ $now.toFormat('dd.MM.yyyy HH:mm') }}`
   - Google access uses OAuth2: a Google Cloud project, the Sheets + Drive APIs, a consent screen with test users, and a Web client with the n8n redirect URI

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

## Compliance & data protection (learning notes)
This is a learning project with test data, not legal advice. These are the points I check before running a lead workflow like this with real people's data.

**Input validation**
- All form fields (Name, Company, Budget) are **required**, and Budget is a **number**. This stops empty or broken leads before they reach the AI ("garbage in, garbage out").

**GDPR (DSGVO)**
| Principle | How this workflow handles it |
|---|---|
| Purpose limitation and transparency | The form says the data is used only to answer the request, and that it is analyzed with AI (Google Gemini) |
| Data minimisation | The form asks only for name, company and budget. No email, address or other personal details |
| Storage limitation | *To do:* delete old leads after a fixed period |
| Integrity and confidentiality | Google 2-step verification; OAuth2 credentials stored only in n8n; the client secret was rotated after it showed up in a screenshot; no keys or sheet IDs in this repo |
| Automated decisions (Art. 22) | The AI only **prioritizes** leads for the sales team and makes no legally significant decision. A human makes the final call (human-in-the-loop) |

**EU AI Act**
- Risk level: **minimal risk**. This is internal lead prioritization, not one of the high-risk uses such as hiring, credit or education.
- If a customer-facing chatbot is added later, the **transparency** duty (Art. 50) applies: users must be told they are talking to an AI.
- **AI literacy** (Art. 4): the people who use the tool should understand its limits. My evaluation showed the AI can sound confident even when the input is wrong.

## What I learned
- n8n basics: workflows, triggers, nodes, items, `Edit Fields`, `If`, expressions, credentials
- Self-hosting n8n with Docker
- **Prompt engineering:** without business rules, the AI rated *Siemens AG* with 800 EUR as **Hot**. With the rules written into the prompt, it rated it **Cold**.
- **Structured output** with an output parser, so later nodes can use single fields
- **Google OAuth2** for a self-hosted n8n: Google Cloud project, APIs, consent screen, client ID/secret, rotating a leaked secret
- One output can feed **several nodes in parallel**; `$('Node name')` reads data from an earlier node
- **Triggers from outside** (form) instead of manual runs; test vs. production URL; publishing a workflow
- **Data normalization:** map external field names to the internal ones in one node
- **Garbage in, garbage out:** when the values were saved as *Fixed* text instead of *Expression*, the AI received `{{ $json.Company }}` literally and still answered confidently with "Hot Lead". Validate the input before the AI sees it
- **Debugging:**
  - an accidental loop
  - an empty `If` condition
  - typos in a field name (`bugget`)
  - `[undefined]` in the prompt preview, which means the field name doesn't match (even an invisible extra space)
  - n8n reconnecting nodes on its own after I deleted one

## How to use
1. In n8n, create a new workflow.
2. Copy the content of [`lead-checker.json`](lead-checker.json) and paste it onto the canvas (Ctrl+V).
3. Add your own credentials (Google Gemini API, Google Sheets OAuth2).
4. In the **Append row in sheet** node, pick your own sheet. It needs the columns `Date, Name, Company, Budget, Status, Reason, Next step`.
5. Click **Execute workflow**.

> No API keys, OAuth secrets or sheet IDs are stored in this repository.

## Next steps
- [x] Structured output (separate `status`, `reason` and `next_step` fields)
- [x] Let the AI decision choose the branch
- [x] Improve the prompt so the AI reliably mentions large enterprises (system message, examples)
- [x] Save the results to Google Sheets, as a simple CRM
- [x] Read leads from a real form instead of test data
- [x] Mark the form fields as required
- [ ] Validate that the budget is > 0 (If node before the AI)
- [ ] Delete leads after a fixed period (storage limitation)
- [ ] Error workflow: notify me when a run fails
- [ ] Host n8n on a server so the form is reachable from the internet
