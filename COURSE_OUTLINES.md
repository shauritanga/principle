# Developer Growth Course Outlines

These course outlines are designed for a software developer who wants to build production-ready systems. They focus on practical skills that improve system design, debugging, scaling, security, reliability, and professional engineering judgment.

## Recommended Learning Order

1. Networking
2. Databases
3. Security
4. DevOps
5. Testing And Quality Engineering
6. Observability And Debugging
7. System Design
8. Cloud Engineering
9. Machine Learning
10. Product And Engineering Thinking

## 1. Networking Course Outline

### Goal

Understand how software communicates across machines and how to debug network problems.

### Modules

- Networking foundations: IP addresses, ports, protocols, packets
- TCP and UDP: connections, reliability, latency, retransmission
- DNS: records, resolution, caching, debugging
- HTTP and HTTPS: requests, responses, headers, status codes, TLS
- APIs: REST, GraphQL, gRPC, webhooks
- Load balancing: reverse proxies, health checks, routing
- Firewalls and security groups
- Latency, bandwidth, timeouts, retries, rate limits
- Network debugging tools: `ping`, `curl`, `dig`, `traceroute`, `netstat`, `tcpdump`

### Practical Projects

- Build a simple HTTP server and client.
- Debug DNS and HTTPS issues.
- Configure a reverse proxy with Nginx.
- Add timeouts and retries to an API client.

## 2. Databases Course Outline

### Goal

Learn how to store, query, protect, and scale application data.

### Modules

- Relational database basics: tables, rows, schemas, constraints
- SQL: select, join, group, indexes, transactions
- Database design: normalization, relationships, migrations
- Indexing and query performance
- Transactions: ACID, isolation levels, locking
- NoSQL basics: document stores, key-value stores, wide-column stores
- Caching: Redis, invalidation, TTLs
- Backups, restores, replication
- Data consistency and scaling

### Practical Projects

- Design a database schema for a real app.
- Optimize slow queries with indexes.
- Add migrations to an application.
- Implement caching safely.

## 3. Security Course Outline

### Goal

Learn how to build software that protects users, data, infrastructure, and business logic.

### Modules

- Security mindset: trust boundaries, threat modeling, attack surfaces
- Authentication: passwords, sessions, JWTs, OAuth, MFA
- Authorization: roles, permissions, access control checks
- Input validation and sanitization
- Common vulnerabilities: SQL injection, XSS, CSRF, SSRF, RCE
- Secrets management: environment variables, vaults, key rotation
- Secure API design: rate limits, safe errors, audit logs
- Dependency security: scanning, updates, supply chain risks
- Infrastructure security: least privilege, IAM, firewalls
- Incident response: detection, containment, recovery

### Practical Projects

- Secure an authentication flow.
- Add role-based authorization to an API.
- Fix common OWASP-style vulnerabilities.
- Add rate limiting and audit logging.

## 4. DevOps Course Outline

### Goal

Learn how to build, deploy, monitor, and operate software safely in production.

### Modules

- Linux fundamentals: shell, processes, permissions, filesystems, system services
- Git workflows: branches, pull requests, rebasing, releases, tags
- CI/CD: automated testing, builds, deployments, rollback strategies
- Containers: Docker images, Dockerfiles, volumes, networking, Compose
- Orchestration: Kubernetes basics, pods, services, deployments, ingress
- Infrastructure as Code: Terraform concepts, environments, state, modules
- Cloud basics: compute, storage, networking, IAM, managed databases
- Monitoring: logs, metrics, traces, dashboards, alerts
- Incident response: debugging production issues, rollback, postmortems

### Practical Projects

- Containerize an application with Docker.
- Build a CI pipeline that runs tests and linting.
- Deploy an app to a cloud server.
- Add logs, metrics, health checks, and alerts.

## 5. Testing And Quality Engineering Course Outline

### Goal

Learn how to prove software works and prevent regressions.

### Modules

- Unit testing
- Integration testing
- End-to-end testing
- Contract testing
- Property-based testing
- Test data management
- Mocking and fakes
- Regression testing
- CI test pipelines
- Test reliability and flakiness

### Practical Projects

- Add tests to an existing app.
- Build an integration test suite.
- Add end-to-end tests for critical flows.
- Fix flaky tests.

## 6. Observability And Debugging Course Outline

### Goal

Learn how to understand what software is doing in development and production.

### Modules

- Logging: levels, structure, correlation IDs
- Metrics: latency, throughput, error rate, saturation
- Tracing: distributed request flow
- Health checks and readiness checks
- Dashboards and alerts
- Debugging production incidents
- Error tracking
- Performance profiling
- Postmortems and learning from incidents

### Practical Projects

- Add structured logs to an app.
- Add metrics and dashboards.
- Trace a request across services.
- Simulate and debug a production incident.

## 7. System Design Course Outline

### Goal

Learn how to design systems that are reliable, scalable, and maintainable.

### Modules

- Requirements: functional and non-functional requirements
- API design and contracts
- Monoliths vs microservices
- Scalability: vertical scaling, horizontal scaling, load balancing
- Reliability: redundancy, retries, circuit breakers, graceful degradation
- Consistency: strong consistency, eventual consistency, tradeoffs
- Queues and background jobs
- Caching strategies
- File storage and object storage
- System design review process

### Practical Projects

- Design a URL shortener.
- Design a chat system.
- Design an e-commerce checkout flow.
- Design a notification system.

## 8. Cloud Engineering Course Outline

### Goal

Learn how modern software runs on cloud infrastructure.

### Modules

- Cloud concepts: regions, availability zones, managed services
- Compute: VMs, containers, serverless
- Storage: object storage, block storage, file storage
- Databases: managed SQL, NoSQL, backups
- IAM: users, roles, policies, least privilege
- Networking: VPCs, subnets, routing, security groups
- Cost management
- Deployment and scaling
- Disaster recovery

### Practical Projects

- Deploy an app to a cloud provider.
- Configure object storage for file uploads.
- Set up a managed database.
- Add IAM permissions safely.

## 9. Machine Learning Course Outline

### Goal

Understand how ML systems work and how to use them responsibly in real software products.

### Modules

- ML fundamentals: features, labels, training, inference
- Supervised learning: classification and regression
- Unsupervised learning: clustering, embeddings, similarity search
- Model evaluation: accuracy, precision, recall, F1, confusion matrix
- Data preparation: cleaning, splitting, leakage, bias
- Neural network basics
- Large Language Models: prompts, embeddings, RAG, agents, evaluation
- ML deployment: model serving, latency, monitoring, versioning
- AI safety: hallucination, privacy, bias, human review

### Practical Projects

- Train a simple classification model.
- Build a semantic search app with embeddings.
- Build a RAG chatbot over your own documents.
- Create an evaluation set for AI responses.

## 10. Product And Engineering Thinking Course Outline

### Goal

Learn how to build software that solves real user and business problems.

### Modules

- Understanding users
- Defining requirements
- Prioritization
- MVP thinking
- Technical tradeoffs
- Writing clear specs
- Communicating engineering decisions
- Measuring product success
- Balancing speed and quality

### Practical Projects

- Write a product requirements document.
- Turn a vague idea into technical tasks.
- Define success metrics for a feature.
- Review tradeoffs for a major technical decision.

## Additional Fields To Be Aware Of

These fields are also worth learning over time, depending on the kind of software you want to build.

### Backend Engineering

- API design
- Authentication and authorization
- Background jobs
- Queues
- Caching
- Database performance
- Service reliability

### Frontend Engineering

- HTML, CSS, and JavaScript fundamentals
- Component architecture
- State management
- Accessibility
- Performance
- Testing user interfaces
- Design systems

### Mobile Engineering

- Native mobile development
- Cross-platform frameworks
- Offline-first design
- Push notifications
- Mobile performance
- App store release workflows

### Data Engineering

- Data pipelines
- ETL and ELT
- Data warehouses
- Batch processing
- Stream processing
- Data quality checks
- Analytics infrastructure

### Software Architecture

- Module boundaries
- Dependency management
- Event-driven architecture
- Domain-driven design
- Architecture decision records
- Technical debt management

### Developer Productivity

- Editor and terminal workflows
- Automation scripts
- Code generation
- Internal tools
- Documentation habits
- AI-assisted development workflows

## How To Use These Outlines

- Pick one course at a time.
- Build the practical projects instead of only reading theory.
- Keep notes for each module.
- Connect each topic back to production readiness.
- Use AI to explain concepts, generate exercises, review your work, and test your understanding.
- Do not move on until you can build, debug, and explain something practical from the course.
