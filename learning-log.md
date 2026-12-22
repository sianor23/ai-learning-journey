# 📓 Learning Log

What I learn each day on my way to working in AI automation. Newest entries are at the top.

---

## 2026-12-22
- **Sales FAQ Agent 2.5: human handoff.** Gave the agent a second tool, `Handoff to human` (Google Sheets → Append row). The AI fills the columns itself with *Defined by agent* (`$fromAI`); n8n fills the date
- Test: price question → handbook search; "150 employees, special offer" → the agent asked for name, company and email; then it called the handoff tool and promised a callback in business hours. An agent that picks between **two tools** on its own
- Hit three API errors in one morning: **429** (free-tier quota, 20/day; an agent uses 2–3 calls per message), **404** (model retired for new users), **400** (new model not compatible with n8n tool calling)
- **Lesson:** models change fast. Read the full error message, and test a new model with tools before switching
- **2.6 started:** restored the full system message (I had overwritten it). Tests: the agent says it is an AI in German (EU AI Act Art. 50) ✅ and refuses off-topic questions ✅. Prompt-injection test is waiting for tomorrow's quota
- Turned on **Retry On Fail**. Lesson: retries help with 503 (server busy) but waste quota on 429

## 2026-12-21
- **Module 2 started:** new project repo [ai-sales-faq-agent](https://github.com/sfaghfourian/ai-sales-faq-agent), one repo per project
- **Workflow vs. agent:** in a workflow I fix every step; an agent gets a goal and tools and decides itself what to use and when
- Built a chat agent (`Chat Trigger` → `AI Agent` + Gemini). Without memory it forgot my name one message later. With `Simple Memory` it remembered. An LLM is stateless; memory means sending the previous messages again each time (more tokens, more cost)
- System message gave it an identity ("Brewy", BerlinBrew Office Coffee) and honesty rules. Without data it still made up small justifications (hallucination)
- **RAG:** wrote a fictional sales handbook. HTTP Request reads it from GitHub (my first API call) → Default Data Loader (4 chunks) → Embeddings (gemini-embedding-001) → Simple Vector Store. A second vector store in "retrieve as tool" mode is the agent's search tool. Same memory key and same embedding model on both sides
- **Embeddings** = meaning turned into ~768 numbers on a "map of meaning", so similar questions (even in other languages) end up near the right chunk
- Evaluation: 5/5 on the facts (prices, recommending BrewPro for 30 people, no 20% discount, no Hamburg delivery, no price for the non-existent "BrewUltra")
- **Lead Checker v4:** leads now come from an **n8n Form Trigger** (Name, Company, Budget) instead of test data
- Learned the difference between the **test URL** (`/form-test/`, only while the editor is listening) and the **production URL** (`/form/`, always on after **Publish**). Published the workflow with a version name and description, like a commit
- **Data normalization:** the `New Lead` node maps the form fields (`Name`) to internal names (`name`), so the AI prompt and the Sheets mapping didn't need to change
- Bug: the values were saved as *Fixed* text, so `{{ $json.Name }}` went literally into the sheet, and the AI still answered confidently ("garbage in, garbage out"). Fix: drag the fields from INPUT, which creates real expressions (green, with `=`)
- Saw n8n's Production Checklist: error notifications, time saved (ROI), MCP. These are topics for later modules
- Omarchy tip: `Super + T` toggles a window between floating and tiling
- **v4.1:** marked all form fields **required** (input validation) and added a privacy note to the form (purpose, AI processing by Google Gemini, secure storage)
- Learned the basics of **GDPR**:
  - personal data
  - purpose limitation, data minimisation, storage limitation, security, accountability
  - telling people when their data goes to a third party (the AI provider)
  - Art. 22, automated decisions → keep a human in the loop
- Learned the basics of the **EU AI Act**:
  - 4 risk levels (Lead Checker is minimal risk)
  - transparency duty for chatbots (Art. 50, in force since Aug 2026)
  - AI literacy (Art. 4)
  - the Digital Omnibus (July 2026) moved the high-risk deadlines to Dec 2027 / Aug 2028
- Added a **Compliance & data protection** section to the Lead Checker README
- **AI tools landscape:** choose by ecosystem (Microsoft 365 → Copilot, Google Workspace → Gemini), task complexity, cost per run, and data privacy. There is no "best" tool, only the best fit
- **Finding automation opportunities:** is it repetitive? does it follow clear rules? how much time does it take (minutes × runs per day → hours per month = ROI)? how bad is a mistake (more risk → more human oversight)? Start small and grow version by version
- ✅ **Module 1 (AI orientation & first automations) complete**
- **Next:** Module 2: AI agents, memory, tools, RAG

## 2026-12-17
- Connected GitHub to Claude, so the project can be committed and pushed straight from my AI assistant
- Learned how the GitHub contribution graph works and why recruiters look at it: steady commits show I am actively learning
- Advice from an AI engineer friend: one repository per project, commit after every step, and pick a small beginner project for each topic (e.g. RAG)
- Wrote a README for the Lead Checker project
- Added a **Structured Output Parser**, so the AI now returns separate `status`, `reason` and `next_step` fields
- Replaced the fixed `If budget > 1000` rule with `If {{ $json.output.status }} == "Hot Lead"`, so the AI's decision picks the branch
- Ran an evaluation with 4 leads (Siemens, Kiosk, BMW, Startup). The status was correct every time, but the "mention large enterprises" rule was skipped for BMW
- Debugging: `[undefined]` in the prompt preview means the field name doesn't match (an invisible space). Also, after I deleted a node, n8n connected New Lead straight to Hot Lead, so both branches ran
- Learned **message roles** (System / User / AI). The system message holds the fixed role, rules, format and examples; the user message holds only the changing data. It also makes prompt injection harder
- Learned **few-shot prompting**: showing 2–3 example answers works better than rules alone
- Moved the rules into a system message and added 2 examples. Re-tested BMW / 200, Kiosk / 5000 and Mercedes-Benz / 3000: **3 / 3 correct**, including a case the examples didn't cover
- Saw a few-shot side effect: the AI sometimes copies an example's sentence word for word
- **Lead Checker v3:** every lead is saved to Google Sheets (a simple CRM)
  - Set up Google OAuth2 for self-hosted n8n: turned on 2-step verification, created a Google Cloud project, enabled the Sheets + Drive APIs, set up a consent screen (External, test user) and a Web client with the redirect URI `http://localhost:5678/rest/oauth2-credential/callback`
  - Security lesson: a client secret showed up in a screenshot, so I rotated it (added a new secret, then disabled and deleted the old one)
  - One node output can feed two nodes in parallel (If + Google Sheets). `$('New Lead').item.json.x` reads data from an earlier node
- **Next:** a real trigger (form) instead of test data

## 2026-12-16
- Built my first n8n workflow, [Lead Checker](n8n-01-lead-checker/): Trigger → Edit Fields → If → Hot / Cold Lead
- Fixed two bugs: an accidental loop (342 items instead of 1) and an empty `If` condition that sent every lead to `true`
- Learned expressions (`{{ $json.budget }}`), items and the INPUT/OUTPUT panels, and read the workflow's JSON
- Got Docker running at boot (`systemctl enable docker`, `--restart unless-stopped`) and reset the n8n password from the CLI
- Added Google Gemini via a `Basic LLM Chain`. The AI rated *Siemens AG* with an 800 EUR budget as **Hot**; after I wrote our business rules into the prompt, it followed them and rated it **Cold**
- **Lesson:** the AI only knows the business rules you write into the prompt
