# Incident Intelligence Platform: End-to-End Task Plan (AI Do not read or change this file)

One checklist, 48 sittings, one finished project. Tick a box only when the task is truly done.

**Goal:** Ship a working, deployed, documented AI-Powered Production Incident Intelligence Platform that proves Senior Backend Engineer skills.

---

## The rules that stop you abandoning it

- [ ] **One sitting = one session below** (60 to 90 minutes). Do not start the next one early.
- [ ] **Every session ends with a git commit and push.** Message format: `S12: add DLQ for failed log events`.
- [ ] **Never start a session without finishing the previous "Done when".** No jumping ahead.
- [ ] **New idea? Write it in `PARKING_LOT.md` and go back to the task.** Nothing from the parking lot gets built until Session 48 is done.
- [ ] **Stuck for 30 minutes? Write the exact error in `STUCK.md`, skip to the next small task in the same session, and come back tomorrow.** Never quit the project over one bug.
- [ ] **Minimum pace: 4 sessions a week.** At 5 per week you finish in about 10 weeks. At 6 per week, about 8 weeks.
- [x] **Public repo from Session 1.** A green CI badge and daily commits keep you honest.

### Scope lock (do not add to this)

Three Spring Boot services, one log generator, one tiny dashboard:

- `ingestion-service`: receives logs and metrics, pushes them to Kafka
- `processor-service`: consumes events, parses, stores, detects anomalies, opens incidents
- `incident-service`: incident APIs, AI summaries, RAG, RCA reports, auth
- `log-generator`: fake microservices that produce normal traffic and planned failures
- `dashboard`: minimal React page (only after the backend works)

**Not in scope:** Python ML service, Elasticsearch, Kubernetes, auto-remediation. Those are stretch goals only after Session 48.

---

## Phase 0: Setup (Sessions 1 to 3)

### Session 1: Repo and rules

- [x] Create a public GitHub repo named `incident-intelligence-platform`.
- [x] Add `README.md` with a 3-line description of the problem you solve.
- [x] Add `.gitignore` (Java, IntelliJ, Maven, Node).
- [x] Create `PARKING_LOT.md` and `STUCK.md` (empty files with a title).
- [x] Copy the scope lock above into `docs/scope.md`.

**Done when:** repo is public and has 5 files pushed.

### Session 2: Install and verify tools

- [ ] Install Java 21, Maven, Docker Desktop, Git, IntelliJ, Postman (or use curl).
- [ ] Run `java -version`, `mvn -v`, `docker --version` and note the output in `docs/setup.md`.
- [ ] Run `docker run hello-world` successfully.
- [ ] Get one LLM API key (OpenAI or Anthropic). Store it in a local `.env`, never in git.
- [ ] Add `.env` to `.gitignore` and confirm `git status` does not show it.

**Done when:** every command works and the key is safe.

### Session 3: Plan the data

- [ ] Write the 5 incident scenarios you will simulate in `docs/scenarios.md`: slow DB query, HTTP 500 spike, Kafka consumer lag, memory leak, bad deployment.
- [ ] For each, write: what logs appear, what metric changes, what the correct root cause is.
- [ ] Sketch the architecture on paper or draw.io and save the image as `docs/architecture-v1.png`.
- [ ] List the 4 main tables on paper: `log_event`, `metric_point`, `incident`, `runbook_chunk`.

**Done when:** you can explain the flow in 60 seconds without looking.

---

## Phase 1: Backend foundation (Sessions 4 to 9)

### Session 4: Local infrastructure

- [ ] Create `docker-compose.yml` with PostgreSQL (use the `pgvector/pgvector` image), Redis, and Kafka (KRaft mode).
- [ ] Run `docker compose up -d` and confirm all 3 containers are healthy.
- [ ] Connect to Postgres with any SQL client and run `SELECT 1`.
- [ ] Run `redis-cli ping` inside the container and confirm `PONG`.
- [ ] Commit the compose file and add start/stop commands to the README.

**Done when:** one command starts the whole infra.

### Session 5: Create the three services

- [ ] Generate 3 Spring Boot 3 projects (start.spring.io): `ingestion-service`, `processor-service`, `incident-service`.
- [ ] Put them in one repo under `services/`.
- [ ] Add a parent `pom.xml` or keep three separate ones (pick one and stay with it).
- [ ] Add a `/actuator/health` endpoint to each.
- [ ] Run all three on ports 8081, 8082, 8083 and hit health with curl.

**Done when:** three services return `UP`.

### Session 6: Database schema

- [ ] Add Flyway to `processor-service` and `incident-service`.
- [ ] Write migration `V1__create_tables.sql` for `log_event`, `metric_point`, `incident`.
- [ ] Add indexes on `service_name` and `timestamp` for log and metric tables.
- [ ] Run the service and verify tables exist in Postgres.
- [ ] Save an ER diagram to `docs/er-diagram.png`.

**Done when:** Flyway creates tables automatically on startup.

### Session 7: Incident entity and CRUD

- [ ] Create the `Incident` entity (id, title, service, severity, status, createdAt, rootCause, summary).
- [ ] Create `IncidentRepository` with Spring Data JPA.
- [ ] Create `POST /api/incidents` and `GET /api/incidents/{id}`.
- [ ] Create `GET /api/incidents` with paging and a `status` filter.
- [ ] Use DTOs, not entities, in the API.

**Done when:** you can create and fetch an incident from Postman.

### Session 8: Validation and errors

- [ ] Add request validation (`@Valid`, `@NotBlank`) on the create endpoint.
- [ ] Add a global `@RestControllerAdvice` returning a clean JSON error.
- [ ] Return 404 for a missing incident and 400 for bad input.
- [ ] Add Swagger UI via springdoc.

**Done when:** bad requests return a readable error, not a stack trace.

### Session 9: Authentication and first tests

- [ ] Add Spring Security with JWT login (one hard-coded admin user is fine).
- [ ] Protect `/api/**` and leave `/actuator/health` open.
- [ ] Write 3 unit tests for the incident service layer.
- [ ] Write 1 integration test using Testcontainers for Postgres.
- [ ] Run `mvn test` and confirm green.

**Done when:** unauthenticated calls get 401 and tests pass.

---

## Phase 2: Event pipeline with Kafka (Sessions 10 to 17)

### Session 10: Ingestion endpoint

- [ ] Define a `LogEvent` JSON shape: timestamp, service, level, message, traceId.
- [ ] Create `POST /ingest/logs` in `ingestion-service` accepting a batch of events.
- [ ] Validate input and reject empty or oversized batches.
- [ ] Return 202 Accepted.

**Done when:** the endpoint accepts a batch from Postman.

### Session 11: Kafka producer

- [ ] Add Spring Kafka to `ingestion-service`.
- [ ] Create topic `logs.raw` with 3 partitions.
- [ ] Publish each event with `service` as the key (so one service stays in one partition).
- [ ] Verify messages using `kafka-console-consumer` inside the container.

**Done when:** posting logs makes them appear in the topic.

### Session 12: Kafka consumer

- [ ] Add Spring Kafka to `processor-service`.
- [ ] Create a consumer group `processor` listening to `logs.raw`.
- [ ] Log each received event to the console first.
- [ ] Save each event to the `log_event` table.

**Done when:** a POST to ingestion ends up as a row in Postgres.

### Session 13: Log parsing

- [ ] Write a `LogParser` class that extracts: level, exception class, HTTP status, duration in ms (if present).
- [ ] Add 6 unit tests with real-looking log lines.
- [ ] Store the parsed fields in new columns (new Flyway migration `V2`).

**Done when:** parser tests pass and columns are filled.

### Session 14: Idempotent consumer

- [ ] Add an `eventId` (UUID) to every event at ingestion.
- [ ] Add a unique constraint on `eventId` in `log_event`.
- [ ] Skip duplicates silently in the consumer.
- [ ] Write a test that sends the same event twice and expects one row.

**Done when:** duplicates never create two rows.

### Session 15: Retries and dead-letter topic

- [ ] Configure retry with backoff (3 attempts) in the Kafka listener.
- [ ] Send failed messages to `logs.raw.DLT`.
- [ ] Create a poison message (bad JSON) and confirm it lands in the DLT.
- [ ] Add a `GET /admin/dlt/count` endpoint or a log line showing DLT size.

**Done when:** a bad message does not block the consumer.

### Session 16: Log generator (part 1)

- [ ] Create a small `log-generator` Java app (or script).
- [ ] Simulate 3 fake services: `vehicle-api`, `payment-service`, `inventory-service`.
- [ ] Send normal traffic (about 20 events per second) to `/ingest/logs`.
- [ ] Add 2 to 3 realistic message templates per log level.

**Done when:** `log_event` fills up with realistic normal logs.

### Session 17: Log generator (part 2)

- [ ] Add a command-line flag to inject a scenario: `--scenario slow-db`.
- [ ] Implement scenarios 1 and 2 from `docs/scenarios.md` (slow DB, HTTP 500 spike).
- [ ] Make the scenario run for a fixed time, then return to normal.
- [ ] Document usage in `log-generator/README.md`.

**Done when:** one command creates a visible failure in your data.

---

## Phase 3: Metrics and anomaly detection (Sessions 18 to 23)

### Session 18: Metrics ingestion

- [ ] Define `MetricPoint`: timestamp, service, name, value.
- [ ] Add `POST /ingest/metrics` and topic `metrics.raw`.
- [ ] Consume and store into `metric_point`.
- [ ] Make the generator emit `latency_ms` and `error_rate` per service every 5 seconds.

**Done when:** metrics flow end to end.

### Session 19: Rolling window stats

- [ ] Write a service that reads the last 5 minutes of `latency_ms` per service.
- [ ] Compute average and standard deviation.
- [ ] Add a unit test with a fixed list of numbers.

**Done when:** the stats function returns correct numbers in a test.

### Session 20: Simple anomaly rule

- [ ] Flag an anomaly when the current value is more than 3 standard deviations above the baseline.
- [ ] Add a second rule: error rate above 5% for 1 minute.
- [ ] Run the check on a schedule (every 30 seconds).
- [ ] Print detected anomalies to the log.

**Done when:** running the slow-db scenario triggers an anomaly log.

### Session 21: Auto-create incidents

- [ ] When an anomaly is detected, call `incident-service` to create an incident (use `RestClient`).
- [ ] Avoid duplicates: do not open a new incident for the same service if one is already OPEN.
- [ ] Attach the anomaly details (metric, value, baseline) to the incident.

**Done when:** a scenario run creates exactly one incident.

### Session 22: Redis cache

- [ ] Cache `GET /api/incidents/{id}` in Redis with a 60-second TTL.
- [ ] Evict the cache entry when an incident is updated.
- [ ] Measure the response time before and after with a simple timing log.
- [ ] Write the numbers in `docs/benchmarks.md`.

**Done when:** repeated reads are measurably faster.

### Session 23: Prometheus and Grafana

- [ ] Add Micrometer and the Prometheus registry to all services.
- [ ] Add Prometheus and Grafana to `docker-compose.yml`.
- [ ] Build one Grafana dashboard: events per second, consumer lag, open incidents.
- [ ] Export the dashboard JSON to `infra/grafana/` and screenshot it.

**Done when:** you can watch a failure scenario live in Grafana.

---

## Phase 4: AI integration (Sessions 24 to 29)

### Session 24: First LLM call

- [ ] Add Spring AI to `incident-service`.
- [ ] Configure the model and read the API key from an environment variable.
- [ ] Create `POST /api/ai/ping` that sends "Say hello" and returns the reply.

**Done when:** you get an LLM reply from your own endpoint.

### Session 25: Incident summary prompt

- [ ] Write a prompt template in a `.st` or text resource file (not hard-coded in Java).
- [ ] Feed it: incident details plus the 20 most relevant error log lines.
- [ ] Create `POST /api/incidents/{id}/summary` that stores the result in the incident.
- [ ] Tell the model in the prompt to say "unknown" when evidence is missing.

**Done when:** an incident gets a readable summary based on real logs.

### Session 26: Structured output

- [ ] Define a Java record `RcaResult`: probableCause, confidence (0 to 1), evidence (list of log IDs), recommendedActions.
- [ ] Use Spring AI structured output to map the reply to the record.
- [ ] Add a fallback when parsing fails (store the raw text, mark as `UNPARSED`).

**Done when:** the API returns typed JSON, not free text.

### Session 27: Safe LLM calls

- [ ] Add Resilience4j to `incident-service`.
- [ ] Put a 20-second timeout and a circuit breaker on the LLM call.
- [ ] Add a fallback that returns a rule-based summary (service name, metric, time window).
- [ ] Test by using a wrong API key and confirm the fallback works.

**Done when:** a broken LLM never breaks your API.

### Session 28: Cost and token logging

- [ ] Log prompt tokens, completion tokens and latency for every LLM call.
- [ ] Store them in an `ai_call_log` table.
- [ ] Add an endpoint showing total calls and total tokens.
- [ ] Limit the log lines sent to the model to a fixed maximum.

**Done when:** you can state how many tokens one RCA costs.

### Session 29: Async AI job

- [ ] Make summary generation run in the background (Kafka topic `incidents.analyze` or `@Async`).
- [ ] Incident status moves: OPEN, ANALYZING, ANALYZED.
- [ ] Poll with `GET /api/incidents/{id}` to see the status change.

**Done when:** creating an incident triggers analysis automatically.

---

## Phase 5: RAG over runbooks (Sessions 30 to 35)

### Session 30: Write runbooks

- [ ] Create `runbooks/` with 8 short markdown files (one per scenario plus general ones such as "High DB latency", "Kafka lag", "HTTP 500 spike").
- [ ] Each file: symptoms, likely causes, how to check, how to fix.
- [ ] Also write 5 fake past incident reports in `runbooks/past-incidents/`.

**Done when:** 13 documents exist and read like real ops notes.

### Session 31: Chunking and embeddings

- [ ] Write a loader that splits each runbook into chunks of about 300 words.
- [ ] Generate embeddings with Spring AI's embedding model.
- [ ] Create the `runbook_chunk` table with a `vector` column and source filename.
- [ ] Add a startup job that indexes runbooks if the table is empty.

**Done when:** the table holds embedded chunks.

### Session 32: Vector search

- [ ] Add a pgvector index (HNSW or IVFFlat).
- [ ] Write a query returning the top 4 chunks by cosine distance.
- [ ] Create `GET /api/knowledge/search?q=...`.
- [ ] Try 5 queries by hand and note whether the right runbook comes back.

**Done when:** "database is slow" returns the DB runbook first.

### Session 33: RAG answers with citations

- [ ] Create `POST /api/assistant/ask` with a question.
- [ ] Retrieve chunks, put them in the prompt, and instruct: answer only from the context.
- [ ] Return the answer plus a list of source filenames.
- [ ] If no chunk scores above your threshold, return "I don't have enough information."

**Done when:** every answer shows its sources.

### Session 34: Add live data to RAG

- [ ] Let the question include a service and time range (for example, `vehicle-api`, last 24 hours).
- [ ] Pull recent errors and metrics for that service and include them in the prompt.
- [ ] Test with "Why did vehicle-api latency increase?" while a scenario is running.

**Done when:** the answer mixes runbook knowledge with real recent data.

### Session 35: Evaluation set

- [ ] Create `eval/questions.json` with 15 questions and the expected runbook for each.
- [ ] Write a test or script that runs all questions and checks if the expected source is in the top 4.
- [ ] Record the hit rate in `docs/evaluation.md`.
- [ ] Improve chunk size or prompt once, re-run, and record the new number.

**Done when:** you have a real retrieval accuracy number.

---

## Phase 6: Root cause analysis engine (Sessions 36 to 39)

### Session 36: Cross-service correlation

- [ ] Group errors by `traceId` and find the earliest failing service in each trace.
- [ ] Add a query: for an incident window, which service had the first error spike?
- [ ] Add it to the AI prompt as a hint ("earliest failing service: X").

**Done when:** a downstream failure is traced back to its source service.

### Session 37: Similar past incidents

- [ ] Embed each resolved incident summary.
- [ ] On a new incident, find the 3 most similar past incidents.
- [ ] Include them in the RCA prompt and in the API response.

**Done when:** a new incident shows links to similar old ones.

### Session 38: RCA report

- [ ] Create `GET /api/incidents/{id}/report` returning: timeline, probable cause, confidence, evidence, recommended actions.
- [ ] Add a markdown export (`?format=md`).
- [ ] Always include evidence log IDs and runbook sources.

**Done when:** you can hand the report to an engineer as is.

### Session 39: Remaining scenarios and human approval

- [ ] Implement scenarios 3 to 5 in the log generator.
- [ ] Add a `recommendedActions` approval flag: actions are suggestions only, never executed automatically.
- [ ] Add `POST /api/incidents/{id}/resolve` where a human enters the final root cause.
- [ ] Run all 5 scenarios and note how often the AI root cause is right in `docs/evaluation.md`.

**Done when:** you have an honest accuracy table for 5 scenarios.

---

## Phase 7: Minimal dashboard (Sessions 40 to 42)

### Session 40: React setup and login

- [ ] Create a Vite React app in `dashboard/`.
- [ ] Build a login form that stores the JWT.
- [ ] Add a CORS config on `incident-service`.

**Done when:** you can log in from the browser.

### Session 41: Incident list and detail

- [ ] Build an incidents table (service, severity, status, time).
- [ ] Build a detail page showing the RCA report and evidence.
- [ ] Refresh the list every 10 seconds.

**Done when:** a scenario run appears on screen without touching the database.

### Session 42: Ask-the-assistant box

- [ ] Add a text box calling `/api/assistant/ask`.
- [ ] Show the answer and source links.
- [ ] Take 3 screenshots for the README.

**Done when:** you can run the full demo from the browser.

---

## Phase 8: Deploy and prove quality (Sessions 43 to 46)

### Session 43: Dockerize everything

- [ ] Write a Dockerfile for each service and the dashboard (multi-stage builds).
- [ ] Add all services to `docker-compose.yml` under a `full` profile.
- [ ] Test from a clean state: `docker compose down -v && docker compose up`.

**Done when:** a fresh machine could run the project with one command.

### Session 44: CI pipeline

- [ ] Create `.github/workflows/ci.yml` that builds and tests all services.
- [ ] Add the build badge to the README.
- [ ] Make sure the CI passes on `main`.

**Done when:** a green badge shows on the repo.

### Session 45: Load test

- [ ] Install k6 (or JMeter).
- [ ] Test `POST /ingest/logs`: 50, 200 and 500 requests per second for 2 minutes each.
- [ ] Record events per second, p95 latency and consumer lag in `docs/benchmarks.md`.
- [ ] Fix one real bottleneck if you find one (batch size, partitions, indexes) and record before and after.

**Done when:** you have real numbers, even small ones.

### Session 46: Deploy to AWS

- [ ] Launch one EC2 instance (start small, set a billing alert first).
- [ ] Install Docker and run the `full` compose profile.
- [ ] Open only the ports you need; keep the database private.
- [ ] Verify the dashboard loads from the public IP and run one scenario.
- [ ] Record a note in the README on how to stop the instance to save cost.

**Done when:** a public URL or demo video proves it works.

---

## Phase 9: Ship and tell the story (Sessions 47 to 48)

### Session 47: Documentation

- [ ] Rewrite `README.md`: problem, demo GIF, architecture diagram, tech stack, quick start, benchmark numbers.
- [ ] Add `docs/decisions.md` with 6 short decisions (why Kafka, DLQ, Redis, pgvector, circuit breaker, human approval) and the trade-off for each.
- [ ] Add a "Known limitations" section. Honest limits look senior.
- [ ] Clean the repo: remove dead code, unused files and secrets (check git history for keys).

**Done when:** a stranger can run it in 10 minutes from the README.

### Session 48: Demo, resume and release

- [ ] Record a 3 to 5 minute demo: inject a failure, watch the incident appear, read the RCA report, ask the assistant a question.
- [ ] Add the demo link to the README.
- [ ] Create a `v1.0.0` GitHub release and tag.
- [ ] Update your resume with only the features you really built and the real numbers from `docs/benchmarks.md`.
- [ ] Write a Medium article about the project and the lessons learned.
- [ ] Prepare answers for these 5 questions: scaling, latency, context, hallucinations, failures.

**Done when:** the project is public, finished and explainable. Celebrate, then and only then open `PARKING_LOT.md`.

---

## Weekly check (5 minutes every Sunday)

- [ ] How many sessions did I finish this week?
- [ ] Is the repo green (CI passing, no half-done branch)?
- [ ] What is the next session number, and when exactly will I sit for it?
- [ ] Did I add anything not in this plan? If yes, move it to the parking lot.

## If you fall behind

Do not restart and do not skip. Cut the work instead: drop the React dashboard (use Swagger and Grafana only), drop scenarios 4 and 5, and drop Session 46 (record the demo locally). The core path that must never be cut is Sessions 1 to 15, 20 to 21, 24 to 27, 30 to 33, 38, 43 to 45 and 47 to 48.
