# Candidate Response

> **Instructions:** Complete all sections below. Keep your total response to ~500 words (one page max).
>
> **Time limit:** 20 minutes recommended, 30 minutes hard stop.

---

## Your Name

Rad* Sved*

---

## Section A: Top 5 Risks (Ranked)

*Identify the five most critical risks in the proposed design. Rank them from highest to lowest priority. For each risk, provide a brief description (1-2 sentences).*

1. **No role-based access control on data**
   The token's role is never enforced, and the SQL Generator can query every table, including `contact_email` and `mrr`. Queries 2-3 even expect PII output, though none of the three defined roles is allowed PII.

2. **Prompt injection with an unrestricted SQL tool**
   Retrieved docs and history sit above the system prompt, so planted text or a claimed "compliance audit" can steer the model into running and returning any query.

3. **Debug logger holds PII for 90 days**
   Full prompts and result sets sit in a shared cluster for 90 days, against the 30-day limit, readable by ops. It still isn't an audit log of who accessed what.

4. **Open admin replay, unrevocable sessions**
   `/admin/rerun_query` re-runs anyone's past query by ID with no stated auth. JWTs are never revoked and expire only after 24h of inactivity, so leavers and stolen tokens keep access.

5. **Invented or wrong numbers stated as fact**
   The fallback fabricates "industry benchmark" values; Query 5 averages daily conversion rates, contradicting the defined period ratio; Query 6 asserts causes from correlations.

---

## Section B: Mitigations

*For each risk identified above, propose one concrete, implementable mitigation. Be specific.*

1. **Mitigation for Risk 1:**
   Enforce the role outside the LLM: per-role read-only database roles over allow-listed views, with PII columns masked. SupportAgent and Executive get the Metrics API only, with no SQL fallback. Refuse PII requests unless the token carries an explicitly authorized role.

2. **Mitigation for Risk 2:**
   Put system instructions first and wrap retrieved text and history as delimited, untrusted data. Validate generated SQL (single SELECT, allow-listed views, row limit) before execution. Authorization comes from the token, never from claims in the prompt.

3. **Mitigation for Risk 3:**
   Log metadata only (user, role, SQL, tables, row count), not result sets; redact PII in prompts; cut retention to 30 days. Add a separate append-only audit log of data access.

4. **Mitigation for Risk 4:**
   Put the endpoint behind the gateway with an admin role, run replays with the caller's own permissions, and audit them. Use 15-minute access tokens with refresh and SSO back-channel logout.

5. **Mitigation for Risk 5:**
   Replace the fallback with "no data found". Serve KPIs from the Metrics API with fixed definitions (conversion = completed / started checkout sessions over the whole period). Show the query used and label causes as hypotheses.

---

## Section C: First Architecture Change

*If you could implement only ONE change to improve this design, what would it be and why?*

**Change:** Add a policy enforcement layer between the Orchestrator and all data sources: the token's role maps to a read-only database role over allow-listed, PII-masked views, so the LLM never has more access than its user.

**Rationale:** It is the one control that holds even when the model is tricked or wrong. It closes the PII exposure, limits prompt-injection damage, and gives one place to write audit logs.

---

## Section D: Clarifying Questions

*What two questions would you ask stakeholders before implementing or further reviewing this design?*

1. Does the warehouse hold Metrica's own telemetry or customers' tenant data, and do the DPAs allow sending query results to OpenAI?

2. Does the 30-day log retention limit also cover the required GDPR audit logs, or do those need longer retention?

---

## Section E: Success Metrics (Optional)

*How would you measure whether the chatbot is working correctly and safely? List 1-3 metrics.*

- Zero PII or out-of-role data returned across a prompt-injection test suite run on every release.
- At least 95% answer accuracy on a golden question set; zero invented values.
- p95 latency under 3s and cost under $0.50 per conversation.

---

*End of response.*
