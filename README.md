# AI-LawFirm

**The goal is to set up legal-practice infrastructure with AI agents and AI development tools — Cursor, Grok Build, and Grok Bot — so one solo lawyer can work with the output of a ten-person firm. That infrastructure is built around Grok today, and is designed to grow into a large-scale AI legal platform for research, case analysis, and litigation support across Korean and international law.**

This public page introduces the project. The working source remains in private repositories. Nothing here is legal advice; a licensed lawyer reviews and approves substantive conclusions and any external action.

---

## Vision

> This section describes the **long-term plan**. It is not what the repositories implement today.

A core goal is to give one practicing lawyer the working capacity of a ten-person firm. That is a **goal**, not a result already measured. The path is to set up legal-practice infrastructure with AI agents and AI development tools such as Cursor, Grok Build, and Grok Bot. The operating package already in the private repos — versioned practice skills, source-verification rules, and a Grok-first workflow — is the first layer of that goal. The larger platform below is how that capacity is meant to scale.

AI-LawFirm’s aim is to become a large-scale AI legal platform and, over time, a domain-specialized legal model. The platform would integrate Korean (domestic) and international legal data in one research and work environment:

- statutes and regulations
- court cases and judgments
- trial and litigation information
- related official legal sources

With that corpus in place, the system is intended to support **legal research, case analysis, and litigation support across jurisdictions** — while keeping a human lawyer in charge of legal judgment, strategy, and filings.

The work already in the private repos (practice skills, source-verification rules, and a Grok-first operating design) is the first layer of that plan: a disciplined way for a lawyer to work with Grok on real matters. The data platform and specialized model are **planned**, not built.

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

Approved **content versions** (policies, practice skills, and templates) are built, integrity-checked, and staged on the lawyer’s machine. Case files stay **outside Git**. The target operating profile uses **Grok** as the single conversation and reporting window, with **ChatGPT** for scheduled research and **Codex** for integrated review. That profile is recorded in the repo as **setup-to-connect**: the rules and contracts are in place; the live product connections and the practice hub are not finished.

An earlier **Grok-only** profile was a temporary operating mode. Its practice modules were kept and adapted into the integrated design.

---

## Key features

Based on what the repositories actually contain:

- **Grok as the lawyer’s window.** Natural-language intake, status, and reporting are designed to go through Grok Bot. Skills are written for Grok private Skills; they are not auto-registered just because the files exist in the repo.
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

**Grok (xAI) is the designed primary interface**, not an afterthought. The lawyer is meant to brief Grok and receive reports from Grok. The package includes Grok integrated-mode rules, bootstrap guidance for the lawyer-side bot, and earlier Grok-only operating material preserved as reference. Official Grok Bot Skill / Routine documentation is cited as a design source.

Honesty about the current state:

- Model IDs are **not** hard-coded. The operator is supposed to record whatever model is actually available in a local profile after a capability check.
- Grok app install is recorded as **user-reported**, not independently verified in the repo.
- Registering private Skills and Routines in the Grok app, and running the manual acceptance tests against a live Bot, are **not** marked complete.
- There is **no** xAI (or other vendor) API client in this package, and no MCP / plugin-marketplace integration code.

**ChatGPT** is assigned scheduled / topic research in the v0.2 profile, with a verified official connector preferred and manual export as fallback. **Codex** is assigned integrated review and drafting against matter text and research results. Both are part of the setup-to-connect profile; they are not claimed as live, tested connections.

Operator-side development may use Cursor, Codex, or Grok as coding assistants. That is separate from the lawyer-side practice Bot, and operator models are not supposed to receive real client matter files.

---

## Architecture

High-level view of the **designed** v0.2 operating path. The practice hub and the Grok / ChatGPT / Codex connections are still in the setup-to-connect stage.

```mermaid
flowchart TB
  subgraph operator [Operator side]
    Dev[Operator PC: Cursor / Codex / Grok as dev tools]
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
    Grok[Grok Bot: intake and reporting]
    GPT[ChatGPT: scheduled research]
    Codex[Codex: integrated review]
  end

  Lawyer[Lawyer] --> Grok
  CI -->|approved bundle| Stage
  Stage -.->|manual apply and verify| Grok
  Grok --> Hub
  Files --> Hub
  Hub --> GPT
  Hub --> Codex
  Codex --> Hub
  GPT --> Hub
  Hub --> Grok
  Grok --> Lawyer
```

Design rules that already shape the package:

- GitHub holds operating standards and programs, not case records or chat URLs.
- Case work should keep running on a previously approved local version if GitHub is temporarily unavailable.
- Sending text or excerpts to Grok, ChatGPT, or Codex counts as cloud processing and needs an explicit scope.
- A local “practice hub” (planned as a constrained Python CLI and local database) would own task state, permissions, and handoff — not the models’ chat memory.
- The operator must not use a development machine as the silent runtime for live matters.

---

## Tech stack

| Area | What the repos show |
| --- | --- |
| Content and policy | Markdown skills, core rules, templates; JSON configs and message contracts |
| Tooling | Python 3, standard library only (validate, bundle, stage, select, roll back) |
| CI | GitHub Actions on `ubuntu-latest` and `windows-latest` |
| Intended client | Grok Bot (xAI), with ChatGPT and Codex in the target profile |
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
- Live ChatGPT research handoff and Codex review connections
- Implementation of the practice hub / CLI
- Automatic app settings sync, background update service, OS ACL enforcement, a matter access-control engine, remote health reporting, automated model evaluation, and automatic confirmation of legal deadlines
- Any large-scale Korean or international legal corpus, or a specialized legal model (see [Vision](#vision))

There are no claimed user counts, accuracy metrics, or production case results.

---

## Roadmap

### Near term (from the repositories)

- Finish connecting the v0.2 profile: Grok window, ChatGPT research handoff, Codex review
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

---
---

# AI-LawFirm (한국어)

**목표는 Cursor, Grok Build, Grok Bot 같은 AI 에이전트·개발 도구로 법률 실무 인프라를 갖춰, 개인 변호사 1명이 10명이 일하는 효과를 내게 하는 것입니다. 지금은 Grok을 창구로 하는 운영 체계를 만들고 있으며, 장기적으로는 한국과 해외의 법령·판례·재판 정보를 아우르는 대규모 AI 법률 플랫폼으로 키우려 합니다.**

이 페이지는 프로젝트를 소개하기 위한 공개 설명입니다. 실제 작업 원본은 비공개 저장소에 있습니다. 여기에 적힌 내용은 법률 자문이 아니며, 실질적인 결론과 대외 행위는 변호사가 검토하고 승인합니다.

---

## 비전

> 이 절은 **장기 계획**입니다. 지금 저장소에 구현되어 있는 상태가 아닙니다.

핵심 목표 중 하나는, 개인 변호사 한 명이 열 명이 일하는 효과를 내게 하는 것입니다. 이미 측정된 성과가 아니라 **목표**입니다. Cursor, Grok Build, Grok Bot 같은 AI 에이전트·개발 도구로 법률 실무 인프라를 세팅하는 것이 그 방법입니다. 비공개 저장소에 있는 운영 패키지(버전 있는 실무 스킬, 원문 검증 규칙, Grok을 창구로 두는 업무 설계)가 그 목표의 첫 층이고, 아래의 더 큰 플랫폼 구상은 그 역량을 관할을 넘어 키우기 위한 다음 단계입니다.

AI-LawFirm은 대규모 AI 법률 플랫폼, 더 나아가 법률 특화 모델로 성장하는 것을 목표로 합니다. 한국(국내)과 해외의 법률 데이터를 하나의 연구·실무 환경으로 모으려 합니다.

- 법령과 규정
- 판례와 판결
- 재판·소송 정보
- 관련 공식 법률 자료

이 자료가 갖춰지면 **법률 리서치, 사건 분석, 소송 지원을 관할을 넘나들며** 돕는 것이 목표입니다. 법률 판단, 전략, 제출·신고의 책임은 언제나 담당 변호사에게 있습니다.

지금 비공개 저장소에 있는 작업(실무 스킬, 원문 검증 규칙, Grok을 창구로 두는 운영 설계)은 그 계획의 첫 층입니다. 변호사가 실제 사건에서 Grok과 일할 때의 운영 규율입니다. 대규모 법률 데이터 플랫폼과 특화 모델은 **계획 단계**이며, 아직 만들어지지 않았습니다.

### 계획 중인 단계

아래는 제안하는 순서이며, 확정된 일정은 아닙니다.

| 단계 | 계획 범위 | 상태 |
| --- | --- | --- |
| 1 | 한국 법령·판례 통합 (공식 1차 자료, 인용 가능성, 불리한 판례 확인) | 계획 |
| 2 | 법원·재판·소송 정보를 더해 사건 분석과 절차 지원 | 계획 |
| 3 | 해외 관할과 국경을 넘는 리서치로 범위 확대 | 계획 |
| 4 | 이 자료와 업무 흐름에 맞는 **Grok 기반** 법률 특화 모델 구축·평가 | 계획 |

---

## 해결하려는 문제

법률 업무는 1차 자료, 반대 논리, 그리고 확인된 사실과 미확인 주장의 구분에 달려 있습니다. 범용 대화 도구는 초안을 빨리 만들 수 있지만, 인용을 지어 내거나, 고객 사실을 공개 검색에 섞거나, 가벼운 동의를 발송·제소 승인으로 오해하기 쉽습니다.

실무에는 일회성 프롬프트가 아니라, 버전 있는 규칙, 검토 가능한 산출물, 실제로 무엇이 적용됐는지 남는 운영 환경이 필요합니다.

## 해결책 (현재 있는 것)

지금의 AI-LawFirm은 비공개 법률 운영 패키지(`legal-ai-ops`)와 짧은 프로젝트 안내 저장소입니다. 변호사 쪽 Grok 업무를 위한 **운영 기준과 배포 콘텐츠의 원본**입니다. 사건자료 저장소도, 원격 PC 제어 서버도, 법률 검토 완료를 보증하는 시스템도 아닙니다.

역할은 둘로 나눕니다.

- **운영자**(Jay Shin)는 규칙, 양식, 시험, 배포, 장애 대응을 맡습니다.
- **변호사**는 사건을 지휘하고, 자료 사용 범위를 정하며, 결과를 검토하고, 법률·대외 행위를 승인합니다.

승인된 **콘텐츠 버전**(정책, 실무 스킬, 양식)을 만들어 무결성을 검사한 뒤 변호사 PC에 올립니다. 사건 원문은 **Git 밖**에 둡니다. 목표 운영 프로필에서는 **Grok**을 유일한 대화·보고 창구로 두고, **ChatGPT**는 예약 연구, **Codex**는 통합 검토를 맡습니다. 저장소에는 이 프로필이 **연결할 셋업(setup-to-connect)** 으로 기록되어 있습니다. 규칙과 형식은 들어 있고, 실제 제품 연결과 현장 허브는 아직 끝나지 않았습니다.

이전에 쓰던 **Grok 단독** 구성은 임시 운영이었습니다. 그때 만든 실무 모듈은 지우지 않고 통합 설계 안으로 옮겼습니다.

---

## 주요 기능

저장소에 실제로 들어 있는 내용입니다.

- **변호사의 창구는 Grok.** 접수, 상태, 보고는 Grok Bot을 통해 이루어지도록 설계되어 있습니다. 스킬은 Grok 비공개 Skill용으로 작성되어 있으며, 파일이 저장소에 있다고 자동 등록되는 것은 아닙니다.
- **실무 모듈 6종** (콘텐츠와 절차이며, 실제 Bot 등록은 아직입니다):
  - 심층 법률 리서치와 반대 논리 검토
  - 허용된 폴더 안에서의 로컬 문서 검색·대조
  - 기업·상사 분쟁
  - M&A 실사와 거래 지원
  - 공개 판례·법령·공시 등 공식 자료 감시
  - 메일·일정 보조 (정의는 되어 있으나, 현재 기능 프로필에서는 **꺼져 있음**)
- **품질·안전 규칙.** 공식 1차 자료를 우선하고, 검증 상태를 표시하며, 읽지 않은 판결의 인용문을 만들지 않습니다. 외부 발송, 서명, 제출, 송금은 별도의 승인입니다. 가벼운 확인을 포괄 승인으로 보지 않습니다.
- **버전 있는 콘텐츠 배포.** Python 표준 라이브러리만 쓰는 도구로 데이터 전용 번들을 만들고, 검사하고, 로컬에 올린 뒤 버전을 고르고 되돌릴 수 있습니다. 콘텐츠 업데이트가 사건자료, 로컬 프로필, 토큰을 바꾸지 못하게 되어 있습니다.
- **인계 형식.** 요청, 연구 결과, 보고의 공통 형식이 있고, 예제는 합성 자료만 씁니다.
- **CI와 시험.** GitHub Actions가 Ubuntu와 Windows에서 저장소 검사와 단위 시험을 돌립니다. 자동 시험은 번들 무결성과 배포 안전이지, 법률 정확도가 아닙니다.
- **데이터 경계.** 실제 사건, 고객명, 인증 정보는 git 저장소, 이슈, CI 로그에 올리지 않습니다.

---

## AI를 쓰는 방식

**Grok(xAI)이 처음부터 중심 창구입니다.** 변호사는 Grok에 지시하고 Grok에게서 보고를 받도록 설계되어 있습니다. 패키지에는 Grok 통합모드 규칙, 변호사 측 봇 등록 안내, 그리고 참고용으로 보존한 이전 Grok 단독 운영 자료가 있습니다. 설계 근거로 Grok Bot Skill / Routine 공식 문서를 인용합니다.

현재 상태에 대한 솔직한 설명:

- 모델 이름은 코드에 **고정되어 있지 않습니다.** 사용 가능한 모델을 확인한 뒤 로컬 프로필에 적도록 되어 있습니다.
- Grok 앱 설치는 **사용자 보고**로 기록되어 있고, 저장소에서 따로 검증된 것은 아닙니다.
- Grok 앱에 비공개 Skill·Routine을 등록하는 일과, 실제 Bot을 대상으로 한 수동 인수 시험은 **완료된 것으로 표시되어 있지 않습니다.**
- 이 패키지에는 xAI(또는 다른 제공자) **API 클라이언트가 없고**, MCP·플러그인 마켓플레이스 연결 코드도 없습니다.

v0.2 프로필에서 **ChatGPT**는 예약·주제 연구를 맡고, 검증된 공식 연결을 우선하며 수동 내보내기를 예비로 둡니다. **Codex**는 사건 원문과 연구 결과를 대조해 통합 검토와 초안을 맡습니다. 둘 다 연결할 셋업의 일부이며, 이미 시험까지 끝난 연결이라고 하지 않습니다.

운영자 쪽 개발에는 Cursor, Codex, Grok을 코딩 보조로 쓸 수 있습니다. 이는 변호사 쪽 실무 봇과 역할이 다르며, 운영자 측 모델에는 실제 고객 사건자료를 보내지 않도록 되어 있습니다.

---

## 아키텍처

아래는 v0.2의 **설계상** 운영 경로입니다. 현장 허브와 Grok / ChatGPT / Codex 연결은 아직 연결할 셋업 단계입니다.

```mermaid
flowchart TB
  subgraph operator [운영자 측]
    Dev[운영자 PC: 개발용 Cursor / Codex / Grok]
    Repo[비공개 GitHub: 정책, 스킬, 양식, 시험]
    CI[CI 검증과 버전 있는 콘텐츠 번들]
    Dev --> Repo --> CI
  end

  subgraph lawyerPC [변호사가 관리하는 PC]
    Stage[검사된 콘텐츠 버전]
    Hub["현장 허브 — 계획, 아직 미구현"]
    Files[로컬 사건자료 — Git 밖]
  end

  subgraph models [목표 모델 역할 — 연결할 셋업]
    Grok[Grok Bot: 접수와 보고]
    GPT[ChatGPT: 예약 연구]
    Codex[Codex: 통합 검토]
  end

  Lawyer[변호사] --> Grok
  CI -->|승인된 번들| Stage
  Stage -.->|수동 적용과 확인| Grok
  Grok --> Hub
  Files --> Hub
  Hub --> GPT
  Hub --> Codex
  Codex --> Hub
  GPT --> Hub
  Hub --> Grok
  Grok --> Lawyer
```

이미 패키지를 규정하는 설계 원칙:

- GitHub에는 운영 기준과 프로그램을 두고, 사건 기록이나 대화 URL은 올리지 않습니다.
- GitHub가 잠시 안 되어도, 이전에 승인한 로컬 버전으로 내부 업무는 이어갈 수 있어야 합니다.
- Grok, ChatGPT, Codex에 본문이나 발췌를 보내는 것도 클라우드 처리이며, 범위를 명시해야 합니다.
- 예정된 현장 허브(제한된 Python CLI와 로컬 DB)가 업무 상태, 권한, 인계를 관리하고, 모델의 대화 기억에 의존하지 않습니다.
- 운영자의 개발 PC를 실제 사건의 조용한 실행 호스트로 쓰지 않습니다.

---

## 기술 구성

| 영역 | 저장소에 있는 것 |
| --- | --- |
| 콘텐츠·정책 | Markdown 스킬, 공통 규칙, 양식 / JSON 설정과 메시지 형식 |
| 도구 | Python 3, 표준 라이브러리만 사용 (검사, 번들, 스테이징, 버전 선택, 되돌림) |
| CI | GitHub Actions (`ubuntu-latest`, `windows-latest`) |
| 목표 클라이언트 | Grok Bot (xAI). 목표 프로필에는 ChatGPT와 Codex도 포함 |
| 목표 실행 환경 | 변호사가 관리하는 Windows PC |
| 예정된 허브 | 단일 호스트의 Python CLI와 로컬 SQLite — 설계만 있고 미구현 |
| 저장소에 없는 것 | 공개 웹앱, 법률 데이터베이스, 학습된 법률 모델, 제공자 API 클라이언트 |

운영 저장소의 현재 패키지 버전은 **0.2.0-draft**입니다 (2026년 11월 8일, Asia/Seoul). 첫 초안 **0.1.0-draft**는 2026년 11월 4일(Asia/Seoul)입니다.

---

## 현재 상태

**초안 운영 패키지이며, 이미 돌아가는 법률 플랫폼이 아닙니다.**

지금 비공개 저장소에 있는 것:

- 운영 기준, 실무 스킬 6종, 양식, 합성 평가 자료, 배포·되돌림 도구
- 목표로 체크인된 v0.2 통합 프로필
- 저장소 검사와 단위 시험 22개가 통과했다고 기록됨 (2026년 11월 4일, Asia/Seoul, Linux 컨테이너와 Windows). CI 검증도 통과로 기록됨
- 조직 `ai-lawfirm`의 비공개 저장소 두 개: `legal-ai-ops`(운영 원본), `ai-lawfirm`(짧은 프로젝트 안내)

같은 저장소 기준으로 **아직 하지 않은 것**:

- 실제 Grok Skill / Routine 등록과 Bot 수동 인수 시험
- 실제 ChatGPT 연구 인계와 Codex 검토 연결
- 현장 허브 / CLI 구현
- 앱 설정 자동 동기화, 백그라운드 업데이트, OS ACL 강제, 사건 접근권한 엔진, 원격 상태 전송, 모델 평가 자동화, 법정기한 자동 확정
- 대규모 한국·해외 법률 데이터집, 또는 법률 특화 모델 ([비전](#비전) 참조)

이용자 수, 정확도 수치, 실제 사건 성과는 주장하지 않습니다.

---

## 로드맵

### 가까운 계획 (저장소에 적힌 것)

- v0.2 프로필 연결 마무리: Grok 창구, ChatGPT 연구 인계, Codex 검토
- 현장 허브 구현과 인수 시험
- 실제 Grok Bot에서 수동 인수 시험을 끝낸 뒤, 승인된 콘텐츠를 실무 환경에 적용
- 실제 오류는 합성 재현으로만 남기고, 고객 자료를 Git에 올리지 않은 채 스킬과 형식을 개선

### 장기 계획 (비전)

[비전](#비전)을 참고하세요. 한국 법령·판례 통합, 재판·소송 정보, 해외 관할, Grok 기반 법률 특화 모델입니다.

---

## 스크린샷과 데모

제품 화면과 짧은 시연을 여기에 추가할 예정입니다. 합성 자료나 공개 사례만 쓰고, 고객·사건 정보는 넣지 않습니다.

- [스크린샷 추가] — Grok에서의 변호사 대화 (가상 사건)
- [스크린샷 추가] — 출처 검증 표시가 있는 연구·보고 결과
- [스크린샷 추가] — 콘텐츠 버전 스테이징과 선택
- [Demo link] — 데모 영상 또는 공개 시연

---

## 만든 사람

**Jay Shin(제이)** 이 AI-LawFirm의 설계와 운영을 담당합니다. 아키텍처, 운영 규칙, 평가 규율, 그리고 국경을 넘는 법률 데이터 플랫폼과 Grok 기반 특화 모델로 가는 길을 맡고 있습니다.

- GitHub: [since2910](https://github.com/since2910)
- X: [X handle]

---

## 소스 코드

`ai-lawfirm` 조직의 작업 저장소는 **비공개**입니다. 이 공개 저장소는 소개용 설명만 담습니다. 소스 코드, 프롬프트, 고객 자료, 인증 정보는 포함하지 않습니다.

프로젝트에 대한 질문은 GitHub 또는 X로 주시면 됩니다.
