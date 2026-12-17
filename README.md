# Munveo — backend

Munveo is an offline document-intelligence appliance for law firms. A lawyer asks about their
matter's documents and gets a short answer in which every statement points to the exact page and
passage it came from. It runs on its own hardware inside the office, and nothing leaves the building.

> **Source code is private; walkthrough on request.**
> This repository is a showcase. It describes the backend; the code lives in a private repository.
> The interface has its own showcase: [munveo-frontend-showcase](https://github.com/FelipeVelasquezQ/munveo-frontend-showcase).

## What the backend does

- **Reads a firm's files.** PDFs, Word, Excel, PowerPoint, CSV and plain text, plus scanned pages and
  photos through text recognition. Files come in by upload or through a watched folder.
- **Answers questions about them.** In the language of the question, in English or Spanish. Every
  statement is tied to a page and passage that opens in the viewer, and when the documents do not say
  something, the answer says so: "not in these documents".
- **Keeps each person to what they may see.** Roles, client matters, ethical walls and per-file access
  levels decide what a person can open, search or be answered from.
- **Organises the library.** Folders, categories with suggestions a person accepts, file versions, a
  Trash with undo, and an audit trail of who changed what.
- **Finds what the files state.** Dates, deadlines and amounts are located and cited, never computed.
- **Runs and updates offline.** It installs from local media and takes signed update packages,
  with rollback if an update fails, so no engineer has to be on site.

## Architecture

### A file, from arrival to answerable

```mermaid
flowchart LR
    A[File arrives<br/>upload or watched folder] --> B[Checked<br/>type, size, duplicates]
    B --> C[Read<br/>text, tables, layout,<br/>text recognition for scans]
    C --> D[Split into passages<br/>with their page]
    D --> E[Keyword index]
    D --> F[Meaning index]
    C --> G[Page images<br/>for the viewer]
    E --> H((Ready to answer))
    F --> H
    G --> H
```

### A question, from asking to a cited answer

```mermaid
flowchart LR
    Q[Question] --> P[Permissions<br/>role, matter, wall, access level]
    P --> S[Search only the files<br/>this person may open<br/>keywords + meaning]
    S --> R[Best passages ranked]
    R --> W[Answer written<br/>from those passages only]
    W --> C{Do the passages<br/>answer it?}
    C -- yes --> A[Answer with citations<br/>page + passage]
    C -- no --> N["Not in these documents"]
```

## Engineering practices

| Rule | How it is enforced |
|---|---|
| **Offline.** No external service, telemetry or remote logging; nothing is downloaded at runtime. | Models ship with the unit, which refuses to start without them. The test suite fails if any code opens an outbound connection. File converters run sandboxed, without network. An on-unit check watches for outbound packets. |
| **Permissions before search.** A file a person may not open never reaches a search, a cache, an export, a log or the model. | One access policy, applied in the database query and again before both indexes are searched. A role-by-route test matrix checks each role against the routes. |
| **Nothing stated without a citation.** | Answers are written only from the passages retrieved for the question. A citation that cannot be matched to its page and passage is dropped, never shown. Honest "not in these documents" answers and off-target citations are measured. Amounts are located, never calculated. |
| **Database migrations only move forward.** Installed units keep their history. | Append-only migrations (over 70), a pre-ship check, and a generated schema snapshot that the suite compares on every run. |
| **Versioned API contracts.** The interface lives in another repository and depends on them. | Over 30 versioned contract documents; changes are additive only, and contract tests check the served routes and shapes. |
| **Quality gates.** A change may not make retrieval or answers worse. | On every pull request: lint, the full test suite, a routing gate and a retrieval gate against a frozen baseline. Answer-quality changes also run a seeded before-and-after comparison on the target hardware. |

## Quality in numbers

- About **4,900 tests** in about **340 test files**, run as **more than 10,000 test cases**.
- **Continuous integration** on every pull request: lint, the full suite, and the routing and
  retrieval gates.

## Stack

Python · FastAPI · SQLite with full-text search · a local vector index · local embedding, reranking
and language models · text recognition for scans · Docker and nginx on the appliance · Alembic
migrations · pytest and Ruff · GitHub Actions.

## How this project was built

Munveo is built by one developer working with an AI coding agent, Claude Code. The split of the work is
deliberate:

- **I own the product and the decisions.** I set the scope, approve the plan of every large change before code
  is written, and review and merge every pull request myself: more than 90 so far, each kept to a
  single concern.
- **The agent works inside written rules.** The repository carries the product's non-negotiables
  (offline, permissions before search, nothing stated without a citation), its architecture, its
  conventions and a step-by-step change process. The agent follows them, and the checks above catch
  it when it does not.
- **Every change is proven, not trusted.** New behaviour gets its test first, and the test must fail on the old code.
  Refactors are compared side by side with the previous version. Changes to permissions, answers or
  the network also go through dedicated reviewer agents before they reach me.
- **The codebase is audited regularly.** Whole-repository audits for correctness, security, dead code
  and quality turn into ranked findings, then into plans I approve, then into small pull requests.

The result is a codebase where the AI does much of the typing, and a person stays accountable for what
ships.

## License

Copyright © 2026 FelipeVelasquezQ. All rights reserved.
