# Agent and Automation Systems

> Four systems for work that runs on a schedule or on an event, with code for the fixed steps, models for the judgment calls, and a person where an action is hard to undo.

**Role:** author · **Stack:** Python, Claude Code skills, Claude API, task queues · **Status:** three run in my own consulting practice, and the fourth is a production design

Two related systems have their own repositories, the [content pipeline](https://github.com/martinterzano/content-pipeline-case-study) and the [job search automation](https://github.com/martinterzano/job-search-automation). The source for the systems below is private.

## Contents

1. [What is built and what production adds](#1-what-is-built-and-what-production-adds)
2. [Shared blackboard across agent teams](#2-shared-blackboard-across-agent-teams)
3. [Recurring site auditor](#3-recurring-site-auditor)
4. [Daily planning assistant](#4-daily-planning-assistant)
5. [Event-driven document extraction](#5-event-driven-document-extraction)
6. [Production requirements for a company](#6-production-requirements-for-a-company)

## 1. What is built and what production adds

| System | State today | In production for a company |
|---|---|---|
| Shared blackboard | In use since November 2026, as versioned files that several agent teams read and write | A database with permissions per team |
| Site auditor | In use, with a scheduled monthly run and a pass or fail evaluator | The same flow in a container, with the company's model key |
| Daily planning | In use every working day, with approval before any change | One login per person and connectors to company tools |
| Document extraction | Design | Queue, workers, and review screen in the company's cloud |

## 2. Shared blackboard across agent teams

Sales, content, web, and project agents each learn things the others need. They share a small set of topic files.

- Each topic has a single owner. Other teams append dated notes, and the owner accepts or discards them.
- Each topic declares its consumers and its update cadence, so a reader can tell when it is stale.
- A task that decides something records which topics it read and what it used.
- A person decides conflicts between teams, from a written analysis with alternatives.

A strategy agent reviews proposals against the whole board. It proposes and never decides.

## 3. Recurring site auditor

An orchestrator runs monthly over a website. Collectors work in parallel (site crawl, competitor pages, search data, AI-answer readiness), a synthesizer compares against the previous snapshot and updates a backlog, and an evaluator rejects the run if a dimension was not covered. The auditor proposes changes and cannot edit the site.

## 4. Daily planning assistant

A collector agent reads tasks, mail, and calendar and returns a faithful summary without classifying. A second, cheaper model condenses newsletters. The main session then classifies by urgency and attention load and proposes the day. Nothing moves without approval.

## 5. Event-driven document extraction

This system is a design and has not been built. Credit files arrive and are turned into structured data.

1. The file lands in storage and a message goes to a queue, which absorbs peaks and retries failures.
2. A worker extracts fields into a fixed schema, with the source page for each one.
3. Deterministic validations check accounting identities, dates, and ID check digits.
4. Files that pass go straight to the credit system. Doubtful ones go to human review, with the fields highlighted.
5. Each correction becomes an evaluation case.

A cheaper model handles the file first and a stronger one takes over when validation fails. A labeled set of files decides the split before launch.

## 6. Production requirements for a company

- A log of every run with inputs, tools, output, tokens, cost, and duration.
- A regression evaluation on every change to code, prompt, or model.
- Models pinned by exact name, spending caps, and an alert when a scheduled job does not run.
- Minimum permissions per tool and secrets kept in the cloud secret manager.
- The model key and the data in the client's own account.

---

Martín Terzano · [Hellium](https://www.helliumlab.com)
