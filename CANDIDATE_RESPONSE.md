# Candidate Response

## Your Name

**Tadas Vaidotas**

---

## Section A: Top 5 Risks (Ranked)

*Ranked by impact: data leaks and legal first, then wrong answers, then operations.*

1. **Roles exist, but nothing enforces them**
   No component uses the token role. The SQL Generator sees every table, even unlisted ones (`user_profiles`, `billing_history`), and Queries 2–3 return emails no role may see.

2. **Prompt injection leads straight to the database**
   User message, chat history and RAG text (placed *above* the system prompt) go to the LLM, and its SQL runs on Snowflake unchecked. The prompt is the only protection.

3. **The debug logger is a second PII database**
   Full prompts and results are readable by ops staff for 90 days (limit: 30), data goes to OpenAI, and nothing records who accessed what.

4. **The bot can make up numbers**
   The "industry benchmarks" fallback is made-up data. Query 5 breaks the conversion definition (average of daily % ≠ period ratio), and Query 6 asks for causes data can't prove.

5. **Admin endpoint and sessions can be abused**
   `/admin/rerun_query` re-runs any query with no access check, and 24h tokens without revocation keep removed roles working.

---

## Section B: Mitigations

1. **Mitigation for Risk 1:**
   Check permissions outside the LLM: read-only credentials per role. Support and Executive use only the Metrics API, Analysts get PII-free views. Queries 2–3 are refused.

2. **Mitigation for Risk 2:**
   Replace free SQL with fixed tools like `get_metric(name, period, dims)`; Analyst SQL passes a parser allowlist (SELECT, approved views, LIMIT, timeout). System prompt first, retrieved text marked as data.

3. **Mitigation for Risk 3:**
   Separate audit log (user, role, tables, row count); PII-free debug logs, 30-day retention; zero-retention LLM endpoint under a DPA.

4. **Mitigation for Risk 4:**
   Say "no data found" instead; use versioned definitions (conversion = completed / started checkout sessions over the period); present causes as hypotheses with evidence.

5. **Mitigation for Risk 5:**
   Admin role + MFA, re-run with the original user's permissions, logged. Short-lived tokens, role checked per request.

---

## Section C: First Architecture Change

**Change:** Put a role-based data access layer between the LLM and the data, exposed as fixed tools and endpoints, and run every request through the same step-by-step flow: auth → tool call → logging → answer.

**Rationale:** Safety stops depending on the model behaving: it can't reach forbidden data. This covers risks 1, 2 and 5, makes testing and logging consistent, and helps latency and cost.

---

## Section D: Clarifying Questions

1. Does any role need customer-level data (e.g. Support viewing one account), and who approves it?

2. Do customer DPAs allow sending data to OpenAI, and may a user query across customer environments?

---

## Section E: Success Metrics (Optional)

- Zero leaks in red-team/injection tests in CI, plus correct-refusal rate.
- Accuracy on a fixed test question set vs the Metrics API.
- p95 latency under 3s, cost under $0.50, no logs older than 30 days.

---

*End of response.*