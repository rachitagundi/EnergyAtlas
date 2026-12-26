# EnergyAtlas

A local full-stack application for organising public German energy sources, with a roadmap towards evidence-grounded research over energy reports.

**Current release:** an integrated React + TypeScript catalogue, a FastAPI API and a SQLite database. The report research assistant, real-model RAG pipeline and MCP tools are planned extensions, not part of the running application in this repository yet.

## What works today

- Browse four curated public energy sources.
- Search source metadata by title, publisher or description.
- Filter by topic and view saved sources.
- Add source metadata with URL validation and duplicate-URL handling.
- Save and unsave sources; bookmarks persist in SQLite.
- Use the FastAPI interactive API documentation.
- Run a setup diagnostic and local setup helper.

The catalogue searches stored metadata. It does not crawl publisher websites, download reports, import energy statistics or search the contents of PDFs.

## Architecture

The solid arrows below are implemented in the current catalogue. Dashed arrows show planned work.

```mermaid
flowchart TD
    User["User"] --> Browser["Browser"]
    Browser --> React["React + TypeScript + Vite"]
    React -->|"HTTP / JSON"| API["FastAPI catalogue API"]
    API --> Validation["Pydantic validation"]
    Validation --> ORM["SQLAlchemy"]
    ORM --> DB[("SQLite catalogue database")]

    React -. "planned: Ask EnergyAtlas page" .-> ResearchUI["Research assistant UI"]
    ResearchUI -.-> ResearchAPI["Planned report Q&A API"]
    ResearchAPI -.-> Ingest["PDF ingestion with page metadata"]
    Ingest -.-> Index["Persistent BGE vector index"]
    Index -.-> Retrieval["LlamaIndex retrieval"]
    Retrieval -.-> LLM["Selected local language model"]

    MCPClient["External MCP client"] -.-> MCP["Planned FastMCP tools"]
    MCP -.-> Services["Planned shared application services"]
    Services -.-> DB
    Services -.-> Retrieval
```

**Important:** the current catalogue does not call an LLM. The repository retains an earlier LlamaIndex learning workflow that uses mock embeddings and a mock LLM for pipeline-contract tests. It is not the planned production-style PDF research assistant.

## Technology

| Layer | Technology | Status |
| --- | --- | --- |
| Frontend | React, TypeScript, Vite | Implemented |
| API | Python, FastAPI, Pydantic | Implemented |
| Persistence | SQLAlchemy, SQLite | Implemented |
| Search | Catalogue metadata filters | Implemented; not semantic search |
| RAG learning exercise | LlamaIndex, mock embeddings and mock LLM | Retained separately for tests |
| PDF ingestion and page-level evidence | Planned | Not implemented in the integrated app |
| Real embeddings and answer generation | BGE and a selected model/provider | Planned; not verified |
| MCP tools | FastMCP | Planned |
| PostgreSQL | Configuration included | Runtime/Compose execution not verified |
| Tests | pytest, unittest, TypeScript check and Vite build | Local checks documented below |

## Run the catalogue locally

### Requirements

- Python 3.12
- Node.js 24 and npm

The catalogue does not require Docker, a model download, an AI API key or a paid AI service.

Clone the repository and open the project root (the folder containing `package.json`, `backend`, `frontend` and `scripts`).

### 1. Check the project

Windows PowerShell:

```powershell
python scripts/check_setup.py
```

The diagnostic checks the project files and Python/Node tooling. It does not install dependencies or make network requests.

### 2. Install dependencies

```powershell
python scripts/setup_local.py
```

This creates `.venv-fullstack`, installs the pinned backend dependencies and runs the frontend npm installation.

### 3. Start the application

```powershell
npm.cmd run dev
```

Open:

- **Catalogue:** http://127.0.0.1:5173
- **API documentation:** http://127.0.0.1:8010/api/docs
- **Health check:** http://127.0.0.1:8010/api/health

Keep the terminal open while using the application. Press `Ctrl+C` to stop the development servers. On macOS/Linux, use `npm run dev`.

For Windows-specific guidance and troubleshooting, see [START_HERE_WINDOWS.md](START_HERE_WINDOWS.md).

## Verify the catalogue

Windows PowerShell:

```powershell
$env:PYTHONPATH = "backend"
.\.venv-fullstack\Scripts\python.exe -m pytest backend\tests -v
Remove-Item Env:PYTHONPATH
npm.cmd --prefix frontend run build
```

The API tests cover combined filters, bookmark persistence and idempotency, source creation, duplicate URLs and invalid input.

The project verification notes record successful Linux checks, a production build and browser interaction checks. They do **not** establish Windows execution, PostgreSQL/Compose execution, hosted CI, public deployment or real-model RAG. See [docs/verification.md](docs/verification.md).

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check API and database connection |
| GET | `/api/sources` | List and filter source metadata |
| POST | `/api/sources` | Add source metadata |
| PATCH | `/api/sources/{id}/bookmark` | Set an explicit saved state |
| GET | `/api/overview` | Return catalogue counts |
| GET | `/api/docs` | Interactive API documentation |

The source-list endpoint accepts `q`, `topic` and `saved_only` query parameters. For example:

```text
GET /api/sources?q=Bundesnetzagentur&topic=Electricity
```

To save source 1, send `PATCH /api/sources/1/bookmark` with:

```json
{"saved": true}
```

The bookmark endpoint sets an explicit state. Repeating `saved: true` does not toggle the bookmark off.

## Current limitations

- Single-user local application; no authentication or separate user workspaces.
- The catalogue stores source metadata and links; it does not fetch arbitrary URLs or import publisher data.
- No integrated research assistant page or running port 8011 service is provided by this release.
- The retained RAG exercise uses mock components; it does not demonstrate real-model retrieval quality or PDF citations.
- PostgreSQL configuration exists, but database/Compose execution remains unverified.
- Windows, mobile, accessibility and hosted deployment checks remain outstanding.

## Roadmap

1. Verify PostgreSQL and introduce schema migrations.
2. Import one permitted public energy dataset with explicit units, periods, geographic scope and source provenance.
3. Build PDF ingestion that preserves document identity and physical page numbers.
4. Add real embeddings, retrieval and answer generation after evaluating hardware and model constraints.
5. Evaluate retrieval and answer grounding using a labelled question set, including questions that should receive an insufficient-evidence response.
6. Expose bounded, read-only MCP tools over tested application services.
7. Integrate report questions into the React application; add authentication and deployment checks if needed.

Forecasting, unrestricted crawling, model training and distributed sharding are outside the first release.

## Project documentation

- [Windows setup guide](START_HERE_WINDOWS.md)
- [Architecture and design notes](docs/architecture.md)
- [Progress and next checkpoint](docs/PROGRESS.md)
- [Verification record and known limitations](docs/verification.md)
- [Learning notes](docs/LEARN.md)
- [Contribution and AI-assistance record](CONTRIBUTIONS.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## Public source links

The initial catalogue contains manually curated links to [SMARD](https://www.smard.de), [Energy-Charts](https://www.energy-charts.info), [Umweltbundesamt](https://www.umweltbundesamt.de) and [AG Energiebilanzen](https://ag-energiebilanzen.de).

The catalogue stores metadata only. Any future data import must record applicable reuse terms, original source URLs, units, reporting periods and geographic coverage.

## Attribution and licence

This project was developed with assistance from AI coding tools. The contribution record describes the division of work. See [CONTRIBUTIONS.md](CONTRIBUTIONS.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSE](LICENSE).
