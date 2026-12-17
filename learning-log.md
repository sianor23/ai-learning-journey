# 📓 Learning Log

What I learn each day on my way to working in AI automation. Newest entries are at the top.

---

## 2026-12-17
- Connected GitHub to Claude, so the project can be committed and pushed straight from my AI assistant
- Learned how the GitHub contribution graph works and why recruiters look at it: steady commits show I am actively learning
- Advice from an AI engineer friend: one repository per project, commit after every step, and pick a small beginner project for each topic (e.g. RAG)
- Wrote a README for the Lead Checker project
- Added a **Structured Output Parser**, so the AI now returns separate `status`, `reason` and `next_step` fields
- Replaced the fixed `If budget > 1000` rule with `If {{ $json.output.status }} == "Hot Lead"`, so the AI's decision picks the branch
- Ran an evaluation with 4 leads (Siemens, Kiosk, BMW, Startup). The status was correct every time, but the "mention large enterprises" rule was skipped for BMW
- Debugging: `[undefined]` in the prompt preview means the field name doesn't match (an invisible space). Also, after I deleted a node, n8n connected New Lead straight to Hot Lead, so both branches ran
- **Next:** better prompt (system message and examples), then save results to Google Sheets

## 2026-12-16
- Built my first n8n workflow, [Lead Checker](n8n-01-lead-checker/): Trigger → Edit Fields → If → Hot / Cold Lead
- Fixed two bugs: an accidental loop (342 items instead of 1) and an empty `If` condition that sent every lead to `true`
- Learned expressions (`{{ $json.budget }}`), items and the INPUT/OUTPUT panels, and read the workflow's JSON
- Got Docker running at boot (`systemctl enable docker`, `--restart unless-stopped`) and reset the n8n password from the CLI
- Added Google Gemini via a `Basic LLM Chain`. The AI rated *Siemens AG* with an 800 EUR budget as **Hot**; after I wrote our business rules into the prompt, it followed them and rated it **Cold**
- **Lesson:** the AI only knows the business rules you write into the prompt
