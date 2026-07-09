# Interview Assistant RAG

A production-ready Retrieval-Augmented Generation (RAG) assistant for senior SDET interview preparation. The assistant answers questions from a curated Markdown knowledge base and cites the source files used to generate each response.

## Problem Statement

Senior SDET interview preparation is broad and fragmented. Candidates are expected to revise automation frameworks, Selenium Java, BDD Cucumber, REST Assured, API testing, Appium, Playwright, Java, Python, SQL, CI/CD, Jenkins, Azure, AWS, Docker, Kubernetes, test strategy, system design, performance, security, accessibility, and leadership scenarios.

Most preparation material is scattered across blogs, videos, notes, and framework examples. This makes it hard to get grounded answers, compare topics, revise consistently, or build a repeatable interview-preparation workflow.

## What This Project Solves

This project provides a one-stop Senior SDET interview preparation assistant backed by a controlled knowledge base. Instead of relying on unbounded model memory, the app retrieves relevant content from approved Markdown documents and generates concise, source-grounded answers.

The project helps users:

- Prepare for senior SDET interviews from a single curated knowledge base.
- Ask natural-language questions about automation, API, mobile, cloud, DevOps, coding, and strategy topics.
- Receive answers grounded in local documents with source citations.
- Evaluate retrieval quality using a golden JSONL dataset.
- Iterate on chunk size, overlap, retrieval `k`, prompts, and model settings.

## Knowledge Base Coverage

The current knowledge base covers:

- Selenium Java frameworks
- Page Object Model
- BDD Cucumber
- Playwright
- Appium
- REST Assured
- API strategy and contract testing
- SQL
- Java core concepts
- Java coding programs
- Python and pytest
- CI/CD strategy
- Jenkins
- Azure DevOps
- AWS for SDETs
- Git, Docker, and Kubernetes
- Test strategy
- SDET system design
- Performance, security, and accessibility testing
- Behavioral and leadership interviews
- Senior SDET interview roadmap

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Python 3.14+ |
| Package manager | uv |
| RAG framework | LangChain |
| Vector database | ChromaDB |
| Embeddings | OpenAI `text-embedding-3-large` |
| Chat model | OpenAI `gpt-4.1-nano` by default |
| UI | Gradio |
| Document format | Markdown |
| Evaluation dataset | JSONL |
| Test framework | pytest |

## Architecture

```text
knowledge_base/*.md
        |
        v
Document loader
        |
        v
Metadata enrichment
        |
        v
Recursive text chunking
        |
        v
OpenAI embeddings
        |
        v
ChromaDB collection
        |
        v
Retriever
        |
        v
RAG prompt + OpenAI chat model
        |
        v
Gradio assistant with cited sources
```

## Project Structure

```text
config/                  Central settings and environment variables
evaluation/              Retrieval and answer evaluation tools
ingestion/               Markdown loading, validation, chunking, and vector indexing
knowledge_base/          Senior SDET interview preparation documents
rag_app/                 Gradio RAG assistant, retriever, prompts, and answer generation
tests/                   Unit tests
README.md                Project documentation
```

## Configuration

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your-openai-api-key

CHROMA_HOST=localhost
CHROMA_PORT=8000
CHROMA_COLLECTION=interview_assistant_docs

CHAT_MODEL=gpt-4.1-nano
EMBEDDING_MODEL=text-embedding-3-large

CHUNK_SIZE=700
CHUNK_OVERLAP=120
RETRIEVAL_K=6

APP_HOST=0.0.0.0
RAG_APP_PORT=7860
EVALUATOR_PORT=7861
```

## Setup

Install dependencies:

```powershell
uv sync
```

Start ChromaDB:

```powershell
uv run chroma run --host localhost --port 8000
```

Keep Chroma running in a separate terminal while ingesting documents or using the app.

## Build the Vector Database

Run ingestion after creating or changing knowledge base files:

```powershell
uv run python -m ingestion.ingest
```

The ingestion pipeline:

1. Loads Markdown files from `knowledge_base/`.
2. Adds metadata such as source path, category, filename, and document path.
3. Validates document content and metadata.
4. Splits documents into chunks.
5. Rebuilds the configured Chroma collection.
6. Stores embedded chunks for retrieval.

## Run the RAG Assistant

```powershell
uv run python -m rag_app.app
```

Default URL:

```text
http://localhost:7860
```

The assistant retrieves relevant chunks from Chroma, sends them to the chat model with a grounding prompt, and returns a concise answer with source filenames.

## Run the Evaluation Dashboard

```powershell
uv run python -m evaluation.evaluator_app
```

Default URL:

```text
http://localhost:7861
```

The evaluation dashboard supports:

- Configuration review
- Retrieval evaluation
- Answer quality evaluation
- Experiment notes for chunking, prompt, model, and retrieval changes

## Run Tests

```powershell
uv run pytest
```

The current unit test validates that the golden evaluation dataset exists and is valid JSONL.

## Golden Dataset

The file `evaluation/tests.jsonl` contains expected questions, keywords, reference answers, categories, and expected source documents. It is used to evaluate whether retrieval returns relevant Senior SDET knowledge base content.

Example JSONL record:

```json
{"question":"What problem does Page Object Model solve?","keywords":["maintainability","locators","test intent"],"reference_answer":"Page Object Model keeps locators and page behavior inside page classes so tests can express user intent and locator changes remain localized.","category":"direct_fact","expected_sources":["automation_frameworks/page_object_model.md"]}
```

## Production Readiness Notes

For production deployment, consider adding:

- Authentication for the Gradio apps.
- Persistent Chroma storage and backup strategy.
- CI pipeline for tests, linting, and knowledge base validation.
- Automated ingestion after approved documentation changes.
- Monitoring for retrieval failures, latency, and answer quality.
- Secrets management through a vault or platform secret store.
- Versioned evaluation reports for prompt and chunking experiments.

## Maintenance Workflow

When adding or updating interview content:

1. Edit or add Markdown files under `knowledge_base/`.
2. Add or update matching records in `evaluation/tests.jsonl`.
3. Run `uv run pytest`.
4. Rebuild the vector database with `uv run python -m ingestion.ingest`.
5. Run retrieval evaluation from the dashboard.
6. Ask sample questions in the RAG assistant and verify citations.

## Current Default Models

The project defaults to:

- Chat model: `gpt-4.1-nano`
- Embedding model: `text-embedding-3-large`

These can be changed through environment variables without changing application code.
