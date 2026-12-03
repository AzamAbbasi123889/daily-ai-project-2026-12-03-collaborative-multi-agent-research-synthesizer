# Implementation Checklist

Build the application yourself using `PROJECT_BRIEF.md`.

## Initial setup

- [ ] Read the project specification.
- [ ] Review the architecture and data model.
- [ ] Create a Python virtual environment.
- [ ] Install and pin the required dependencies.
- [ ] Configure credentials through environment variables.
- [ ] Review the data privacy and security requirements.

## Project acceptance criteria

- [ ] POST /research/query returns 202 and a UUID
- [ ] Task is persisted in Postgres with status 'queued'
- [ ] All four agents execute in sequence for each task
- [ ] Workflow logs are stored in Neo4j as nodes/relationships
- [ ] Returned summary contains at least one citation per major claim
- [ ] Each citation points to a source document whose snippet contains the exact quoted phrase
- [ ] GET /research/status/{id} returns 'completed' after <2 min for typical queries
- [ ] GET /research/result/{id} returns JSON with fields: summary, citations, source_urls
- [ ] Set up FastAPI skeleton with Docker
- [ ] Create PostgreSQL + Redis containers
- [ ] Implement Task model and POST /research/query endpoint
- [ ] Add LangGraph DAG with placeholder agents
- [ ] Wire async task runner to trigger DAG
- [ ] Persist DAG state in Neo4j
- [ ] Integrate SerpAPI for web search
- [ ] Implement text extraction (BeautifulSoup / PyPDF)
- [ ] Store documents and embeddings in pgvector
- [ ] Build Validation Agent using cosine similarity over embeddings
- [ ] Create Summarization Agent with LLM prompting (citation placeholders)
- [ ] Connect agents in DAG and store final JSON result
- [ ] Write unit & integration tests (pytest)
- [ ] Add OpenTelemetry tracing and basic Grafana dashboard
- [ ] Create GitHub Actions CI workflow
- [ ] Docker‑compose production stack (FastAPI, Postgres, Neo4j, Redis)
- [ ] Unit tests for each FastAPI route (200/400 responses)
- [ ] Mocked LangGraph DAG tests verifying agent order
- [ ] Integration test that runs full pipeline on a sample query and asserts presence of ≥2 citations
- [ ] Load test with locust for 20 concurrent users measuring latency
- [ ] Dockerfile builds a slim Python image (python:3.11‑slim)
- [ ] docker‑compose.yml defines services: api, postgres, neo4j, redis, otel‑collector
- [ ] GitHub Actions workflow builds image, runs tests, pushes to Docker Hub
- [ ] Deploy to Render (free tier) or Fly.io using the built image; environment variables for API keys are injected via secret store

## Before completion

- [ ] Implement the planned MVP features.
- [ ] Add unit and integration tests.
- [ ] Run the test suite.
- [ ] Measure the evaluation metrics in the brief.
- [ ] Record actual results and known limitations.
- [ ] Document setup and deployment.
- [ ] Update the README to reflect the implemented features.
- [ ] Add only verified outcomes to your resume.
