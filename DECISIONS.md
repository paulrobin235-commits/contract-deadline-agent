# Decisions

One entry per structural choice. Newest at the bottom.

---

## 2026-12-18 · Problem: deadline tracking for freelance contracts
**Decision:** V1 focuses on one job: extracting and tracking deadlines in freelance service contracts.
**Why:** dates are right or wrong, so extraction quality can be measured field by field. That makes a strong evaluation story.
**Rejected:** risky-clause detection and template comparison (harder to evaluate objectively); a generic "all documents" agent (no clear user, no possible evaluation).
**Open risk:** the pain may be too weak (few contracts per freelancer, a calendar already covers it). To be validated with 5 freelancer interviews before building the evaluation set.

## 2026-12-18 · Priority: hireability over business
**Decision:** when portfolio and business goals conflict, portfolio wins: clean public code, measured evaluations, case study in English.
**Why:** the project's first goal is to land an AI engineering role.

## 2026-12-18 · Multi-provider through an existing routing library
**Decision:** compare 3 to 4 models behind one interface, using an existing library (e.g. LiteLLM) rather than a custom abstraction.
**Why:** the value is the measured comparison (accuracy, cost, latency), not the plumbing.

## 2026-12-18 · V1 interface: web app, French and English
**Decision:** a web app with a FR/EN language switch.
**Rejected:** email forwarding (cheaper to build, kept as a later option); chat bot.

## 2026-12-18 · Pipeline first, agent second
**Decision:** V1 is an extraction pipeline with human validation. An agent comes later, only for ambiguous clauses.
**Why:** an agent is slower, costlier and less predictable. It is only worth it where the path cannot be written in advance.

## 2026-12-18 · Local environment: WSL2 + Docker Desktop
**Decision:** develop in Ubuntu under WSL2, with Docker Desktop.
**Rejected for now:** Docker Engine installed directly in Ubuntu (closer to production, used later on the VPS).

## 2026-12-18 · Durations in months: end date = last day included
**Decision:** when a contract states a duration in months from date D, the end date is the last day of performance, included: D + N months − 1 day (contract_02: 2027-01-15 + 12 months → 2028-01-14).
**Why:** common practitioner reading for contract durations; the start day is the first day of performance.
**Rejected:** D + N months (2028-01-15), by analogy with the "quantième à quantième" rule of the French Code of Civil Procedure (art. 640–642), which governs procedural deadlines, not contract terms. Defensible, so not wrong.
**Consequence:** such fields are flagged in `annotations.csv` (`ambiguous_fields`), and so are the dates derived from them (`non_renewal_deadline`). The system must surface the ambiguity and ask the user to confirm, never pick silently. In evaluation, a flagged field counts as correct only if the model flags the doubt.

## 2026-12-19 · What I write by hand
**Decision:** I write the schema, prompts and evaluation myself. Plumbing can be written by Claude Code, on condition that I can predict, explain and modify it without the agent.
**Why:** judging agent-written code matters more than typing it; schema, prompt and evaluation are where an AI engineer adds value.
**Rejected:** writing everything by hand (slow, low value on plumbing); delegating everything (cannot defend or debug the code).
