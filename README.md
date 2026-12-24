# EnergyAtlas

A full-stack workspace for finding, organising and asking questions about public German energy sources and reports.

EnergyAtlas combines two parts:

- a **source catalogue** for browsing public German energy sources, filtering them by topic, adding source links and saving favourites/bookmarks; and
- a **local research assistant** that answers questions over report PDFs and shows the supporting passages, including the PDF name and page number, alongside the answer.

> **Current status:** the catalogue front end and the research assistant currently run as separate local services. The catalogue runs on port `5173` with its API on port `8010`; the research assistant prototype runs locally on port `8011`. Integrating the assistant as a page inside the main front end is the next step.

## Overview

Public renewable-energy reports contain valuable information, but finding one specific figure or statement in a long PDF can take a long time. EnergyAtlas is being built to make those sources easier to organise and question without losing sight of where an answer came from.

The catalogue provides the organised source layer: curated links, topic filters, saved sources and persistent bookmarks. The research assistant provides the question-answering layer: it retrieves relevant passages from report PDFs and generates a local answer grounded in those passages.

The catalogue itself does not call a language model. The separate research assistant is the part that uses embeddings, semantic retrieval and a local LLM.

## Features

### Source catalogue

- Four curated links to original energy publishers.
- Search by source title, publisher or description.
- Topic filters and a saved-sources view.
- A form for adding source metadata with validated URLs.
- Persistent favourites/bookmarks stored in SQLite.
- Interactive API documentation.
- A setup diagnostic that detects incomplete project extractions.

Catalogue search currently searches source metadata, not the contents of linked pages. Report-content search is handled by the research assistant prototype.

### Research assistant (local prototype)

- PDF processing that preserves page-level source information.
- Semantic search with BGE embeddings and LlamaIndex, so retrieval works by meaning and not only by exact keywords.
- Local answer generation with Qwen2.5 via Ollama.
- Answers grounded in retrieved passages rather than generated from the model's general knowledge alone.
- Evidence references shown next to the answer, including the supporting passage, PDF name and page number.
- An MCP retrieval tool, so compatible AI applications can query the report search as a tool.
- Local-first design: the prototype is intended to run on the user's own machine.

The assistant was tested locally on the German Environment Agency's *Renewable Energy in Germany 2025* report. A question about renewable electricity development returned a sourced answer in about 28 seconds.

> **Evidence note:** retrieved passages are evidence for the reader to check. They are not independently verified citations, and a fluent answer can still be wrong if the retrieved passage does not actually support it. Checking answers against their sources is a core part of this project.

## Architecture

```mermaid
flowchart TD
    UI["React + TypeScript catalogue"] --> API["FastAPI catalogue API"]
    API --> DB["SQLAlchemy + SQLite"]

    AssistantUI["Research assistant UI<br/>local prototype, port 8011"] --> AssistantAPI["Research assistant service"]
    AssistantAPI --> PDF["PDF processing<br/>page-level metadata"]
    PDF --> Index["BGE embeddings + LlamaIndex<br/>semantic retrieval"]
    Index --> Evidence["Evidence passages<br/>PDF name + page"]
    Evidence --> LLM["Qwen2.5 via Ollama<br/>local answer generation"]
    MCP["MCP retrieval tool"] --> Index

    UI -. "integration planned" .-> AssistantUI
```

The solid connections describe the current local pieces. The dashed connection is the planned integration of the research assistant into the main catalogue front end.

### Key design decisions

- **Separate interface and application logic:** React makes HTTP requests; FastAPI validates them and performs database operations.
- **Explicit saved state:** a bookmark request sets `saved=true` or `saved=false`. Repeating the same request does not toggle the result.
- **Sources before answers:** report answers should be traceable to a passage, PDF and page, not presented as unsupported model output.
- **Local model, checkable evidence:** Qwen2.5 runs locally through Ollama, while the retrieved passages remain visible so the answer can be checked.
- **Catalogue and assistant stay separate for now:** the catalogue remains a reliable source-management application while the assistant prototype is evaluated and then integrated.
- **Small, verifiable steps:** features are marked complete only after their behaviour has been checked.

## Core technologies

| Layer | Technology | Current use |
| --- | --- | --- |
| Frontend | React, TypeScript, Vite | Catalogue interface and API calls |
| Backend | Python, FastAPI, Pydantic | Validation and catalogue API routes |
| Database | SQLAlchemy, SQLite | Source metadata and favourites |
| PDF processing | Page-aware extraction | Report text with PDF/page references |
| Retrieval | BGE embeddings, LlamaIndex | Semantic search over report passages |
| Local LLM | Qwen2.5 via Ollama | Answer generation from retrieved passages |
| Tool interface | MCP | Report retrieval tool for compatible AI applications |
| Testing | pytest, unittest | API behaviour, setup checks and RAG foundation contracts |
| Automation | GitHub Actions configuration | Checks configured; remote results reported separately |
| Next database | PostgreSQL | Configuration included; execution pending verification |

## How to run the catalogue

### 1. Requirements

Use Python 3.12, Node.js 24 and npm for the tested dependency set.

No model download, AI API key or Docker installation is needed for the catalogue.

Clone the repository and open the folder containing `backend`, `frontend` and `package.json`.

### 2. Check the project

In Windows PowerShell:

```powershell
python scripts/check_setup.py
```

The diagnostic reports the Python and Node versions and checks that required files are present. It makes no network requests and installs nothing.

If it reports missing files, re-extract or re-clone the project into a new folder. Do not copy individual files from older checkpoints into this folder.

### 3. Install dependencies

```powershell
python scripts/setup_local.py
```

This creates `.venv-fullstack`, installs the pinned backend dependencies and runs `npm ci` for the frontend. It uses `python` directly and does not require the Windows `py` launcher.

### 4. Start the catalogue

```powershell
npm.cmd run dev
```

Open:

- Application: <http://127.0.0.1:5173>
- API documentation: <http://127.0.0.1:8010/api/docs>
- Health check: <http://127.0.0.1:8010/api/health>

Keep the terminal running. Press `Ctrl+C` to stop both servers.

On Linux, run the same Python setup commands and use `npm run dev`.

See [START_HERE_WINDOWS.md](START_HERE_WINDOWS.md) for Windows instructions and troubleshooting.

## How to run the research assistant

The research assistant currently runs as a separate local prototype on port `8011`. It requires the local report files, the embedding/retrieval setup and Qwen2.5 available through Ollama.

<!-- TODO before publishing run instructions: replace this placeholder with the exact assistant start command after verifying it from a clean checkout. Do not publish a command that has not been run successfully. -->

```text
[Add the exact verified local start command for the research assistant here.]
```

After starting it, open:

- Research assistant: <http://127.0.0.1:8011>

The next development step is to integrate this assistant into the main React front end as a “Research Assistant” / “Ask EnergyAtlas” page, so catalogue, bookmarks and report questions live in one application.

## Interactive walkthrough: catalogue

1. Browse the four starting sources.
2. Search for `Bundesnetzagentur` to find SMARD.
3. Clear the search and choose the `Renewables` topic.
4. Save a source using its bookmark button.
5. Open Saved sources and refresh the page.
6. Add another source using its original URL and a short description.
7. Try adding the same URL again to see duplicate-source handling.

The application creates `energyatlas.db` in the project root. This file stores local metadata and favourites and is excluded from Git.

This is currently a single-user local application. Bookmarks are shared within its database. Authentication and separate user workspaces are not implemented.

## Catalogue API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check the API and database connection |
| GET | `/api/sources` | List and filter source metadata |
| POST | `/api/sources` | Add source metadata |
| PATCH | `/api/sources/{id}/bookmark` | Set the saved state |
| GET | `/api/overview` | Return catalogue counts |
| GET | `/api/docs` | Open interactive documentation |

Source listing accepts `q`, `topic` and `saved_only` query parameters.

Example: `GET /api/sources?q=Bundesnetzagentur&topic=Electricity`

To save source 1, send `PATCH /api/sources/1/bookmark` with:

```json
{"saved": true}
```

## Testing

### Catalogue API — Windows PowerShell

```powershell
$env:PYTHONPATH = "backend"
.\.venv-fullstack\Scripts\python.exe -m pytest backend\tests -v
Remove-Item Env:PYTHONPATH
npm.cmd --prefix frontend run build
```

The API suite checks combined filters, bookmark persistence across app restarts, repeated bookmark requests, duplicate URLs and invalid input.

### Separate RAG foundation

The original mock workflow retains its own dependencies and environment:

```powershell
python -m venv .venv-rag
.\.venv-rag\Scripts\python.exe -m pip install -r requirements.txt -c constraints-py312.txt
.\.venv-rag\Scripts\python.exe -m unittest discover -s tests -v
.\.venv-rag\Scripts\python.exe checkpoint.py
```

The original `top_k` learner exercise is unchanged. Local checks do not by themselves establish Windows, PostgreSQL or hosted CI results.

## Where LlamaIndex fits

The catalogue itself does not use LlamaIndex. LlamaIndex is used in the research-assistant side of the project for semantic retrieval over report passages, together with BGE embeddings.

The repository also contains the earlier RAG foundation exercise (`checkpoint.py` and `workflow.py`), which used mock embeddings and a prompt-echo model to check indexing, retrieval and response-synthesis contracts. That exercise should not be confused with the local research assistant prototype, which retrieves real report passages and generates answers with Qwen2.5 via Ollama.

## Public source links

The initial catalogue contains manually curated links to:

- [SMARD](https://www.smard.de)
- [Energy-Charts](https://www.energy-charts.info)
- [Umweltbundesamt](https://www.umweltbundesamt.de)
- [AG Energiebilanzen](https://ag-energiebilanzen.de)

The catalogue stores metadata only. It does not automatically download reports or import these publishers' statistics. Future imports should record access/reuse terms, source URLs, units, periods and geographic scope.

## Limitations

- The research assistant is a local prototype and is not yet integrated into the main front end.
- Retrieved passages are evidence to check, not independently verified citations.
- Retrieval quality still needs systematic evaluation with a labelled question set.
- The assistant should say when the retrieved evidence is insufficient instead of producing an unsupported answer; improving this behaviour is part of the evaluation work.
- This is currently a single-user local application without authentication or hosted deployment.
- PostgreSQL configuration is included, but execution still needs verification.

## Future improvements

- Integrate the research assistant into the main front end as a dedicated page.
- Publish verified clean-checkout run instructions for the assistant, including model and report setup.
- Evaluate retrieval and answer grounding on a labelled set of questions before tuning.
- Improve handling of questions that lack sufficient supporting evidence.
- Evaluate hybrid retrieval and reranking after the current baseline is measured.
- Add structured region, year and metric queries with units and sources.
- Import one public energy dataset through a repeatable validation pipeline.
- Display a chart based on verified imported data.
- Verify the catalogue in browser interaction tests.
- Verify PostgreSQL and introduce schema migrations.
- Add authentication and deployment checks for hosted use.

Forecasting, automatic crawling and distributed sharding are outside the first release.

## Project documentation

Additional project documentation is kept in the [`docs`](docs/) folder. Windows setup help is in [START_HERE_WINDOWS.md](START_HERE_WINDOWS.md), and the contribution/AI-assistance record is in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Attribution and licence

EnergyAtlas was built with substantial help from AI coding tools. The project owner's main work included defining the problem, checking that answers matched their sources, and deciding how evidence should be shown. AI assistance is recorded in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

Upstream attribution remains in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). See [LICENSE](LICENSE) and the upstream notices for applicable terms.
