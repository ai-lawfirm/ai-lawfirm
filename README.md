# AI-LawFirm

**The goal is to set up legal-practice infrastructure with AI agents and AI development tools — Cursor, Grok Build, and Grok Bot — so one solo lawyer can work with the output of a ten-person firm. Grok Bot is the central interface and workflow agent; the Grok app and model handle reasoning and research; Cursor and Grok Build are used to build and review the infrastructure. The system is designed to grow into a large-scale AI legal platform for research, case analysis, and litigation support across Korean and international law.**

This public page introduces the project. The working source remains in private repositories. Nothing here is legal advice; a licensed lawyer reviews and approves substantive conclusions and any external action.

---

## Vision

> This section describes the **long-term plan**. It is not what the repositories implement today.

A core goal is to give one practicing lawyer the working capacity of a ten-person firm. That is a **goal**, not a result already measured. The path is to set up legal-practice infrastructure with AI agents and AI development tools such as Cursor, Grok Build, and Grok Bot. **Grok Bot** is the front desk that runs the workflows; the **Grok** app and model (chat, reasoning, and deep research) do the reasoning and research; **Cursor** and **Grok Build** are used to build and review the infrastructure. The operating package already in the private repos — versioned practice skills, source-verification rules, and a Grok Bot-first workflow — is the first layer of that goal. The larger platform below is how that capacity is meant to scale.

AI-LawFirm’s aim is to become a large-scale AI legal platform and, over time, a domain-specialized legal model. The platform would integrate Korean (domestic) and international legal data in one research and work environment:

- statutes and regulations
- court cases and judgments
- trial and litigation information
- related official legal sources

With that corpus in place, the system is intended to support **legal research, case analysis, and litigation support across jurisdictions** — while keeping a human lawyer in charge of legal judgment, strategy, and filings.

The work already in the private repos (practice skills, source-verification rules, and a Grok Bot-first operating design) is the first layer of that plan: a disciplined way for a lawyer to work with Grok Bot and the Grok model on real matters. The data platform and specialized model are **planned**, not built.

### Planned phases

These phases are a suggested sequence, not a committed delivery schedule.

| Phase | Planned scope | Status |
| --- | --- | --- |
| 1 | Integrate Korean statutes and precedents (official primary sources, citability, adverse-authority checks) | Planned |
| 2 | Add court and trial / litigation information to support matter analysis and procedure | Planned |
| 3 | Extend coverage to international jurisdictions and cross-border research | Planned |
| 4 | Build a domain-specialized legal model on **Grok**, trained and evaluated for this corpus and these workflows | Planned |

---

## The problem

Legal work depends on primary sources, contrary authority, and a clear line between a confirmed fact and an unverified claim. General-purpose chat tools can draft quickly, but they are easy to misuse in a law practice: they may invent citations, mix client facts into a public search, or treat a casual “OK” as permission to send a letter or file a claim.

A practicing lawyer also needs a stable operating environment — versioned rules, reviewable outputs, and a record of what was actually applied — not a pile of one-off prompts.

## The solution (what exists today)

Today, AI-LawFirm is a **private legal-operations package** (`legal-ai-ops`) plus a small project pointer repository. It is the source of operating standards and deployable content for a lawyer-facing Grok workflow. It is **not** a case-file store, a remote-PC control server, or a system that certifies a legal review as complete.

The package separates two roles:

- **Operator** (Jay Shin) maintains rules, templates, tests, releases, and incident handling.
- **Lawyer** directs the matter, sets what data may be used, reviews results, and approves legal and external actions.

Approved **content versions** (policies, practice skills, and templates) are built, integrity-checked, and staged on the lawyer’s machine. Case files stay **outside Git**. The target operating profile uses **Grok Bot** as the single conversation and reporting window, with the **Grok** app and model for reasoning and research. That profile is recorded in the repo as **setup-to-connect**: the rules and contracts are in place; the live product connections and the practice hub are not finished.

An earlier **Grok-only** profile was a temporary operating mode. Its practice modules were kept and adapted into the integrated design.

---

## Key features

Based on what the repositories actually contain:

- **Grok Bot as the lawyer’s window.** Natural-language intake, status, and reporting are designed to go through Grok Bot, the workflow agent. Skills are written for Grok Bot private Skills; they are not auto-registered just because the files exist in the repo.
- **Six practice modules** (content and procedures; live Bot registration is still pending):
  - Deep legal research and contrary-authority review
  - Local document search and comparison, limited to approved folders
  - Corporate / commercial disputes
  - M&A due diligence and transaction support
  - Monitoring of public cases, statutes, disclosures, and related official sources
  - Mail and calendar assistance (defined, but turned **off** in the current capability profile)
- **Quality and safety rules.** Prefer official primary sources; mark verification status; do not invent quotations from unread judgments; keep outbound send, signature, filing, and payment behind a separate approval — a casual confirmation is not a blanket authorization.
- **Versioned content release.** A Python (standard library) toolchain builds a data-only bundle, validates it, stages it locally, lets the operator select a version, and supports rollback. Content updates are not allowed to alter matter files, local profiles, or tokens.
- **Structured handoff formats.** Shared request, research-result, and report contracts, with synthetic examples only.
- **CI and tests.** GitHub Actions runs repository validation and unit tests on Ubuntu and Windows. Automated tests cover bundle integrity and staging safety, not legal accuracy.
- **Data boundary.** No real matters, client names, or credentials belong in the git repos, issues, or CI logs.

---

## How AI is used

**Grok Bot** is the designed primary interface and workflow agent — the front desk. The lawyer is meant to brief Grok Bot and receive reports from it. The package includes Grok Bot integrated-mode rules, bootstrap guidance for the lawyer-side bot, and earlier Grok-only operating material preserved as reference. Official Grok Bot Skill / Routine documentation is cited as a design source.

Honesty about the current state:

- Model IDs are **not** hard-coded. The operator is supposed to record whatever model is actually available in a local profile after a capability check.
- Grok app install is recorded as **user-reported**, not independently verified in the repo.
- Registering private Skills and Routines in the Grok app, and running the manual acceptance tests against a live Bot, are **not** marked complete.
- There is **no** xAI (or other vendor) API client in this package, and no MCP / plugin-marketplace integration code.

**Grok** (the Grok app and model) is used for reasoning and research, including chat, reasoning, and deep research. That role is distinct from Grok Bot, which runs the practice workflows. It is not claimed as a live, fully tested connection for every research path.

**Cursor** and **Grok Build** are the AI development and agent tools used to build and review this infrastructure — code, content, and change review. That work is separate from the lawyer-side Grok Bot, and operator-side tools are not supposed to receive real client matter files.

---

## Architecture

High-level view of the **designed** v0.2 operating path. **Grok Bot** is the primary interface and workflow agent. The **Grok** app and model provide reasoning and research. The practice hub is still in the setup-to-connect stage.

```mermaid
flowchart TB
  subgraph operator [Operator side]
    Dev[Operator PC: Cursor / Grok Build]
    Repo[Private GitHub: policies, skills, templates, tests]
    CI[CI validation and versioned content bundle]
    Dev --> Repo --> CI
  end

  subgraph lawyerPC [Lawyer-controlled PC]
    Stage[Staged, hashed content version]
    Hub["Practice hub — planned, not built"]
    Files[Local matter files — outside Git]
  end

  subgraph models [Target model roles — setup to connect]
    GrokBot[Grok Bot: central interface and workflow agent]
    GrokApp[Grok app/model: reasoning and research]
    Cursor[Cursor and Grok Build: infrastructure build and review]
  end

  Lawyer[Lawyer] --> GrokBot
  CI -->|approved bundle| Stage
  Stage -.->|manual apply and verify| GrokBot
  GrokBot --> Hub
  Files --> Hub
  Hub --> GrokApp
  GrokApp --> Hub
  Hub --> GrokBot
  Dev --> Cursor
  Cursor --> Repo
  GrokBot --> Lawyer
```

Design rules that already shape the package:

- GitHub holds operating standards and programs, not case records or chat URLs.
- Case work should keep running on a previously approved local version if GitHub is temporarily unavailable.
- Sending text or excerpts to Grok Bot or the Grok app and model counts as cloud processing and needs an explicit scope.
- A local “practice hub” (planned as a constrained Python CLI and local database) would own task state, permissions, and handoff — not the models’ chat memory.
- The operator must not use a development machine as the silent runtime for live matters.

---

## Tech stack

| Area | What the repos show |
| --- | --- |
| Content and policy | Markdown skills, core rules, templates; JSON configs and message contracts |
| Tooling | Python 3, standard library only (validate, bundle, stage, select, roll back) |
| CI | GitHub Actions on `ubuntu-latest` and `windows-latest` |
| Intended client | **Grok Bot (xAI)** as the central interface and workflow agent; the **Grok** app and model for reasoning and research; **Cursor** and **Grok Build** to build and review the infrastructure |
| Intended host | A lawyer-controlled Windows PC |
| Planned hub | Python CLI and local SQLite on a single host — design only, not implemented |
| Not in the repos | A public web app, a legal database, a trained legal model, vendor API clients |

Current package version in the ops repo: **0.2.0-draft** (8 November 2026, Asia/Seoul). The first draft, **0.1.0-draft**, is dated 4 November 2026 (Asia/Seoul).

---

## Current status

**Draft operating package, not a production legal platform.**

In the private repos today:

- Operating standards, six practice skills, templates, synthetic evaluation fixtures, and release/rollback tooling
- v0.2 integrated profile checked in as the intended setup
- Repository validation and 22 unit tests reported passing (4 November 2026, Asia/Seoul), on a Linux container and on Windows; CI validation also reported passing
- Organization `ai-lawfirm` owns two private repositories: `legal-ai-ops` (the ops source) and `ai-lawfirm` (a short project pointer)

Explicitly **not** done, according to the same repos:

- Live Grok Skill / Routine registration and manual Bot acceptance tests
- Live supporting research-handoff connections
- Implementation of the practice hub / CLI
- Automatic app settings sync, background update service, OS ACL enforcement, a matter access-control engine, remote health reporting, automated model evaluation, and automatic confirmation of legal deadlines
- Any large-scale Korean or international legal corpus, or a specialized legal model (see [Vision](#vision))

There are no claimed user counts, accuracy metrics, or production case results.

---

## Roadmap

### Near term (from the repositories)

- Finish connecting the v0.2 profile: Grok Bot as the window, Grok for reasoning and research, and Cursor / Grok Build for infrastructure review
- Build and acceptance-test the practice hub
- Complete manual acceptance on a real Grok Bot, then apply approved content in a live practice setting
- Keep improving skills and contracts from synthetic reproductions of real errors, without putting client data in Git

### Longer term (planned vision)

See [Vision](#vision): Korean law and precedent integration, court and trial data, international jurisdictions, and a Grok-based specialized legal model.

---

## Screenshots and demo

Product screenshots and a short walkthrough will be added here. They will use synthetic or public examples only — no client or matter data.

- [스크린샷 추가] — lawyer conversation in Grok (synthetic matter)
- [스크린샷 추가] — research / report output with source-verification marks
- [스크린샷 추가] — content version staging and selection
- [Demo link] — demo video or public walkthrough

---

## About the builder

**Jay Shin** designs and operates AI-LawFirm: the architecture, operating rules, evaluation discipline, and the path toward a cross-border legal data platform and Grok-based specialized model.

- GitHub: [since2910](https://github.com/since2910)
- X: [X handle]

---

## Source code

The working repositories under the `ai-lawfirm` organization are **private**. This public repository is a showcase description only. It does not include source code, prompts, client data, or credentials.

Questions about the project can be directed to Jay via GitHub or X.
