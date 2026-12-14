# Scope Lock (do not add to this)

Three Spring Boot services, one log generator, one tiny dashboard:

- **ingestion-service**: receives logs and metrics, pushes them to Kafka
- **processor-service**: consumes events, parses, stores, detects anomalies, opens incidents
- **incident-service**: incident APIs, AI summaries, RAG, RCA reports, auth
- **log-generator**: fake microservices that produce normal traffic and planned failures
- **dashboard**: minimal React page (only after the backend works)

## Not in scope

Python ML service, Elasticsearch, Kubernetes, auto-remediation. Those are stretch goals only after Session 48.
