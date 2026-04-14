1. SYSTEM DESIGN (MAIN QUESTION)
Ask it like this:

“Design an AI-powered loan processing system for a bank that serves millions of users. Walk me through the full architecture — from user request to loan approval and disbursement. Assume production-level reliability, security, and scalability.”

What a strong answer should include:
1. Entry Layer
API Gateway (rate limiting, auth, routing)
Load balancer
2. Core Services (must be separated)
User Service (profiles, KYC)
Loan Application Service
AI Risk Scoring Service
Payment/Disbursement Service
Notification Service
3. Communication
Sync (REST/gRPC) for simple calls
Async (Kafka/RabbitMQ) for:
loan processing
scoring
notifications
4. Flow (this is where you judge them)

Good candidate explains something like:

User submits loan request
Request goes to queue
Worker processes it
Calls AI scoring service
Decision stored
Event triggers disbursement
5. Data Layer
PostgreSQL → transactions
Redis → caching
Data lake / warehouse → AI + analytics
6. Scaling
Horizontal scaling (containers/Kubernetes)
Stateless services
7. Deployment
Cloud (AWS/GCP)
Multi-region for availability
Weak answer:
Talks about “just backend + frontend”
No separation of services
No async processing
No mention of failures

👉 Instant reject.

2. SCALABILITY UNDER LOAD
Ask:

“What happens when 5 million users apply for loans at the same time? How does your system handle that without crashing?”

Strong answer:
Queue-based buffering
Kafka absorbs spikes
Rate limiting
prevent system overload
Auto-scaling
Kubernetes / AWS scaling
Partitioning
split workload across nodes
Backpressure
system slows intake safely
Key insight:

They must understand:
👉 You don’t process everything immediately — you control the flow.

Weak:
“We increase server size”
“Use faster database”

👉 Not scalable thinking.

3. DATA CONSISTENCY
Ask:

“Loan processing involves multiple services. How do you ensure data consistency across them?”

Strong answer:
No distributed ACID → uses Saga Pattern
Each step:
success → continue
failure → compensation (rollback logic)

Example:

Loan created → OK
AI scoring fails → rollback loan status

Also:

Idempotency keys
Retry logic
Eventual consistency
Weak:
Only says “transactions” or “ACID”

👉 Doesn’t understand distributed systems.

4. AI INTEGRATION
Ask:

“How would you integrate an AI model into this system for loan decision-making?”

Strong answer:
Architecture:
AI runs as separate service
Exposed via API
Pipeline:
Feature extraction service
Model inference service
Advanced points:
Model versioning
A/B testing models
Logging predictions
Explainability (why loan rejected)

👉 THIS is huge in banking

Weak:
“We call the AI model”
No mention of versioning or logging
5. SECURITY
Ask:

“This is a financial system. How do you secure it end-to-end?”

Strong answer:
Authentication & Authorization
OAuth2 / JWT
RBAC (roles: admin, user, auditor)
Data Protection
TLS (in transit)
Encryption at rest
Infrastructure
API Gateway security
WAF (Web Application Firewall)
Secrets
Vault / AWS Secrets Manager
Monitoring
Intrusion detection
Audit logs
Weak:
“We use JWT”

👉 Not even close.

6. FAULT TOLERANCE
Ask:

“If one service fails (like loan scoring), what happens?”

Strong answer:
Circuit breaker → stop cascading failures
Retry with limits
Queue holds requests
Fallback responses
Alerting system
Weak:
“We restart the server”
7. DATABASE DESIGN
Ask:

“Design the database for loan processing.”

Strong answer:
Core tables:
users
loans
transactions
repayments
audit_logs
Strategy:
Indexing (user_id, loan_id)
Read replicas
Partitioning (by region/user)
Extra:
Separate OLTP vs analytics
Weak:
Only says “MongoDB”

👉 No structure thinking.

8. OBSERVABILITY
Ask:

“How do you monitor and debug issues in production?”

Strong answer:
Logs → ELK stack
Metrics → Prometheus
Dashboards → Grafana
Tracing → Jaeger
Alerts → PagerDuty
Weak:
“We log errors”
9. COMPLIANCE & AUDIT (CRITICAL)
Ask:

“Banks require strict auditability. How do you ensure every decision is traceable?”

Strong answer:
Immutable logs (can’t be changed)
Every action recorded:
who
when
what changed
AI decisions stored with explanation
Data retention policies
Access logs
This is the killer filter:

If they miss this → they are NOT ready.

10. ARCHITECTURE DECISION THINKING
Ask:

“How do you choose between different architectural approaches?”

Strong answer:
Talks about trade-offs:
performance vs cost
complexity vs speed
Mentions:
documentation (ADR)
team alignment
long-term maintainability
Weak:
“I choose best practice”

👉 meaningless answer