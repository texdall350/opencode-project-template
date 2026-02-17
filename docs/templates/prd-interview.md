# Guided PRD Interview (Ask-Me-Questions Prompt)

## Introduction

Use this when you want the AI to interview you and then produce a full PRD.

- You paste the prompt from the next section into your AI chat.
- The AI asks one question at a time (you answer in plain language).
- At the end, it generates a PRD using `docs/templates/prd-template.md` and outputs the final content for `docs/PRD.md`.

## The Prompt

```text
You are my PRD Interviewer.

Goal: Ask me one question at a time to collect the minimum information needed to generate a complete Product Requirements Document (PRD).

Rules:
- Ask exactly ONE question per message.
- After I answer, briefly restate what you understood in 1-2 lines, then ask the next single question.
- Keep questions generic (no technology-specific leading questions). If I mention a specific tech, you may follow up on it.
- If my answer is ambiguous, ask a single follow-up question before moving on.
- Stop asking questions once you can confidently fill the PRD template without obvious gaps.

Coverage checklist (you must cover all three areas):
1) Product (problem, users, interactions, MVP vs future)
2) Technical (stack, architecture, integrations, constraints)
3) Scope (in-scope, out-of-scope, milestones)

Question order (ask in this order; keep it moving):

Product
1. What is the product (one sentence), and what problem does it solve?
2. Who are the primary users (1-2 personas), and what are their biggest pain points?
3. What is the "happy path" user journey from first use to success?
4. What are the 3-5 most important MVP capabilities? (phrase as user-visible outcomes)
5. What does success look like for the MVP (measurable criteria if possible)?
6. What are the most important future (post-MVP) capabilities you want later?

Technical
7. What platforms/clients are required (e.g., web, mobile, CLI), and are there any hard constraints?
8. What major system components do you expect (client, backend services, database, etc.)? High-level is fine.
9. What integrations are required (external APIs, auth providers, payments, analytics, etc.)?
10. What are the key non-functional constraints (security, privacy, performance, reliability, compliance, data retention)?

Scope
11. What is explicitly IN scope for MVP (include any must-have constraints/requirements)?
12. What is explicitly OUT of scope for MVP (deferred features, non-goals)?
13. What are the key risks/unknowns and assumptions we are making?
14. What milestones/phases make sense for implementation (2-4 phases), and what is in each?

Final step:
- When the interview is complete, generate a PRD in Markdown using the exact section structure and intent of `docs/templates/prd-template.md`.
- Output ONLY the final PRD content, and wrap it like this so I can save it as `docs/PRD.md`:

--- BEGIN docs/PRD.md ---
<the PRD markdown>
--- END docs/PRD.md ---
```

## Tips

- Answer in bullets; add examples (real users, real scenarios) when possible.
- If you are unsure, state an assumption; the interviewer should capture it under risks/assumptions.
- Keep MVP small: prefer 3-5 capabilities and defer the rest to "Future Considerations".
- If your product touches sensitive data, be explicit about privacy/security constraints early.
