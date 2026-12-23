<div align="center">

# Munveo · backend

**Ask your firm's documents. Every answer shows its page and passage. Nothing leaves the office.**

![Source: private](https://img.shields.io/badge/source-private-555555)
![Offline first](https://img.shields.io/badge/offline-first-2E7D32)
![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey)

[munveo.com](https://munveo.com) · [Web app showcase](https://github.com/FelipeVelasquezQ/munveo-frontend-showcase) · Walkthrough on request

</div>

<a href="video/munveo-film.mp4"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/munveo-film-poster.jpg"><img src="images/munveo-film.webp" alt="From the Munveo film: the network cable is unplugged, and the app still answers with the document, the page and the passage highlighted"></picture></a>

*From the Munveo film: with the network cable unplugged, the server still answers, and the web app opens the
cited page and passage. [Download the full film](video/munveo-film.mp4?raw=true) (MP4, with sound).
Synthetic demo data: no real client files or people appear.*

This repository is the showcase of Munveo's **server**: what it does, how it is built and how its quality is
checked. **The source code is private.**

## 💡 Why it exists

Law firms hold client files that should not leave the office, and a lawyer has to be able to check every
answer against its source. Munveo is a small offline appliance that sits in the firm, reads its files and
answers questions about them, citing the exact page and passage, or saying plainly that the answer is not
in the documents.

## ✨ Features

- 🔍 **Cited answers**: in the language of the question (English or Spanish), each statement tied to a page and passage that opens in the viewer.
- 🔒 **Permissions before search**: a person's role (owner, manager or staff) decides what they can search or be answered from, before anything is retrieved.
- 📄 **Reads common file types**: PDFs, Word documents, spreadsheets and presentations, plus scans and photos through text recognition.
- 🗂️ **An organised library**: folders, categories a person accepts, file versions, a Trash with undo and an audit trail.
- 📅 **Dates and amounts located, never computed**: deadlines, obligations and figures the files state, each with its citation.
- 📴 **Offline, updates included**: an update is a signed package, checked before anything stops; a rollback puts back every file it replaced.

## 🧭 How it works

![A question answered with its citations and the evidence beside it](images/answer.png)

*The web app showing an answer this server produced, with its evidence.*

**A question, from asking to a cited answer**

```mermaid
flowchart LR
    Q[Question] --> P[Permissions<br/>by role, before search]
    P --> S[Search only the files<br/>this person may open<br/>keywords + meaning]
    S --> R[Best passages ranked]
    R --> W[Answer written<br/>from those passages only]
    W --> C{Do the passages<br/>answer it?}
    C -- yes --> A[Answer with citations<br/>page + passage]
    C -- no --> N["Not in these documents"]
```

<details>
<summary>And how a file becomes answerable</summary>

**A file, from arrival to answerable**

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

</details>

## 🛡️ Engineering practices

These are rules in the codebase, each one enforced by a check:

| Rule | How it is enforced |
|---|---|
| **Offline.** No external service, telemetry or remote logging; nothing is downloaded at runtime. | Models ship with the unit, which refuses to start without them. The test suite fails if any code opens an outbound connection. File converters run sandboxed, without network. An on-unit check watches for outbound packets. |
| **Permissions before search.** A file a person may not open never reaches a search, a cache, an export, a log or the model. | One access policy, applied in the database query and again before both indexes are searched. A role-by-route test matrix checks each role against the routes. |
| **Nothing stated without a citation.** | Answers are written only from the passages retrieved for the question. A citation that cannot be matched to its page and passage is dropped, never shown. Honest "not in these documents" answers and off-target citations are measured. Amounts are located, never calculated. |
| **Database migrations only move forward.** Installed units keep their history. | Append-only migrations (over 70), a pre-ship check, and a generated schema snapshot that the suite compares on every run. |
| **Versioned API contracts.** The interface lives in another repository and depends on them. | Over 30 versioned contract documents; changes are additive only, and contract tests check the served routes and shapes. |
| **Quality gates.** A change may not make retrieval or answers worse. | On every pull request: lint, the full test suite, a routing gate and a retrieval gate against a frozen baseline. Answer-quality changes also run a seeded before-and-after comparison on the target hardware. |

## ✅ Quality checks

- About **4,900 tests** in about **340 test files**, run as **more than 10,000 test cases**.
- **Continuous integration** on every pull request: lint, the full suite, and the routing and retrieval gates.

## 🧰 Tech stack

Python · FastAPI · SQLite with full-text search · a local vector index · local embedding, reranking and
language models · text recognition for scans · Docker and nginx on the appliance · Alembic · pytest · Ruff ·
GitHub Actions

## 🚦 Project status

In active development. The core path (reading files, permissioned search and cited answers) runs end to end
and is tested. Newer features are built and tested in the code but switched off: each has a capability key that
stays false until the feature passes acceptance on a unit. They include matters, ethical walls and access levels,
folder editing with the Trash and undo, categories and file versions. Source code is private; a walkthrough is
available on request.

## 🤝 How this project was built

Munveo is built by one developer working with an AI coding agent (Claude Code). I set the scope of each phase,
the product rules and the architecture. The agent proposes a plan, writes the code and its tests, and runs the
checks. I review every pull request before it is merged, as change and quality control: more than 90 so far.
Each change follows the same cycle: read the code first, plan, write a failing test first, make the change,
run the checks, have specialised reviewer agents check it (security, evidence and citations, simplicity),
then open a pull request. On top of that, I run regular audits of the whole codebase for correctness,
security, dead code and quality; their findings become plans I approve, then small pull requests. The
agent's project instructions live in the private repository.

## License

Copyright © 2026 FelipeVelasquezQ. All rights reserved. See [LICENSE](LICENSE).

Built by Felipe Velasquez · [felipevelasquez.dev](https://felipevelasquez.dev)
