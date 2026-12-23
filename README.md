# Agent and Automation Systems in Production Form

> Four designs for work that runs on a schedule or on an event, with code for the fixed steps, models for the judgment calls, and a person where an action is hard to undo.

**Role:** author · **Stack:** Python, Claude Code skills, Claude API, task queues · **Status:** production architecture. The first three run in my own consulting practice.

Two related systems have their own repositories, the [content pipeline](https://github.com/martinterzano/content-pipeline-case-study) and the [job search automation](https://github.com/martinterzano/job-search-automation). The source for the systems below is private.

## Contents

1. [Shared blackboard across agent teams](#1-shared-blackboard-across-agent-teams)
2. [Recurring site auditor](#2-recurring-site-auditor)
3. [Daily planning assistant](#3-daily-planning-assistant)
4. [Event-driven document extraction](#4-event-driven-document-extraction)
5. [What production adds](#5-what-production-adds)

## 1. Shared blackboard across agent teams

Sales, content, web, and project agents each learn things the others need. They share a small set of topic files.

- Each topic has a single owner. Other teams append dated notes, and the owner accepts or discards them.
- Each topic declares its consumers and its update cadence, so a reader can tell when it is stale.
- A task that decides something records which topics it read and what it used.
- A person decides conflicts between teams, from a written analysis with alternatives.

A strategy agent reviews proposals against the whole board. It proposes and never decides.

## 2. Recurring site auditor

An orchestrator runs monthly over a website. Collectors work in parallel (site crawl, competitor pages, search data, AI-answer readiness), a synthesizer compares against the previous snapshot and updates a backlog, and an evaluator rejects the run if a dimension was not covered. The auditor proposes changes and cannot edit the site.

## 3. Daily planning assistant

A collector agent reads tasks, mail, and calendar and returns a faithful summary without classifying. A second, cheaper model condenses newsletters. The main session then classifies by urgency and attention load and proposes the day. Nothing moves without approval.

## 4. Event-driven document extraction

Credit files arrive and are turned into structured data.

1. The file lands in storage and a message goes to a queue, which absorbs peaks and retries failures.
2. A worker extracts fields into a fixed schema, with the source page for each one.
3. Deterministic validations check accounting identities, dates, and ID check digits.
4. Files that pass go straight to the credit system. Doubtful ones go to human review, with the fields highlighted.
5. Each correction becomes an evaluation case.

A cheaper model handles the file first and a stronger one takes over when validation fails. A labeled set of files decides the split before launch.

## 5. What production adds

- A log of every run with inputs, tools, output, tokens, cost, and duration.
- A regression evaluation on every change to code, prompt, or model.
- Models pinned by exact name, spending caps, and an alert when a scheduled job does not run.
- Minimum permissions per tool and secrets kept in the cloud secret manager.
- The model key and the data in the client's own account.

---

Martín Terzano · [Hellium](https://www.helliumlab.com)
