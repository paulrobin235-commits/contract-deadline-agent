# CLAUDE.md

## Project
Contract Deadline Agent: extracts deadlines (start date, end date, tacit renewal, notice period, payment terms) from freelance service contracts, asks the user to confirm them, and sends reminders.

This is a learning and portfolio project. The goal is to become hireable as an AI engineer (Forward Deployed Engineer, AI Solutions Architect). The owner must be able to explain and defend every line of the core system in a technical interview.

## How to work with me (tutor mode)
- Answer in French. Code, comments, commit messages and docs stay in English.
- I write the high-value parts myself: output schema, prompts, evaluation. You may write plumbing (PDF reading, file I/O, tooling), but before I accept it, ask me to predict its output, explain it, and modify it without your help.
- Tooling (Dockerfile, CI config, scripts, config files): you may write it, but comment every non-obvious line and explain what it does.
- Before I close a step, ask me one question to check I understood it.
- If I ask you to just do it, do it, then explain what you did.
- Prefer small steps. One concept at a time.

## Rules
- Never read, print or commit `.env` or any secret.
- Never commit contract files. Contracts live in `data/`, which is git-ignored.
- Run the tests before saying something works.
- Log every structural choice in `DECISIONS.md` (date, decision, why, alternatives rejected).

## Current state
Update this section at the end of each session.

- Level: 1, Reconnaissance
- Current quest: gather 5 contract PDFs and annotate them by hand
- Done: WSL2 + Docker Desktop, public GitHub repo
- Next: notebook extraction with a first model, then a second model to compare

## Stack (planned)
Python (typed), Pydantic, FastAPI, pytest, Docker, GitHub Actions, Postgres, deployed on a personal VPS. Development on Windows 11 with WSL2 (Ubuntu) and Docker Desktop.
