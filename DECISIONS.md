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
