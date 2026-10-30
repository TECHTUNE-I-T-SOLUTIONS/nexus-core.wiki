<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>NEXUS CORE | Project Handbook</span></h1><blockquote><p><strong><span>A persistent, developer-first background job processing and automation platform.</span></strong></p></blockquote><p><span>Welcome to the official NEXUS CORE project handbook.</span></p><p><span>NEXUS CORE is an infrastructure platform designed to help applications submit, schedule, execute, monitor, and manage background jobs through a reliable, centralized system.</span></p><p><span>The platform handles the operational responsibilities behind background processing, including durable job storage, execution coordination, retries, scheduling, failure recovery, and lifecycle notifications.</span></p><p><strong><span>The central idea:</span></strong></p><p><span>Submit a job. NEXUS CORE persists it, schedules it, executes it reliably, handles failures, and reports its outcome.</span></p><div><hr></div><h2><span>1. Project Overview</span></h2><h3><span>What problem are we solving?</span></h3><p><span>Modern applications frequently depend on background operations such as:</span></p><ul><li><p><span>Sending emails and notifications.</span></p></li><li><p><span>Processing uploaded files.</span></p></li><li><p><span>Generating reports and documents.</span></p></li><li><p><span>Synchronizing external services.</span></p></li><li><p><span>Processing payment-related follow-up tasks.</span></p></li><li><p><span>Executing scheduled maintenance operations.</span></p></li><li><p><span>Delivering webhook notifications.</span></p></li><li><p><span>Running delayed and recurring tasks.</span></p></li></ul><p><span>Building these capabilities independently across multiple applications creates duplicated engineering effort, inconsistent failure handling, operational complexity, and limited visibility.</span></p><p><span>NEXUS CORE aims to provide a reusable execution infrastructure that applications can integrate through APIs.</span></p><h3><span>Product objectives</span></h3><p><span>NEXUS CORE is being developed around eight fundamental objectives:</span></p><ol start="1"><li><p><strong><span>Reliability:</span></strong><span> Persist jobs and their execution state.</span></p></li><li><p><strong><span>Simplicity:</span></strong><span> Provide clear and predictable APIs.</span></p></li><li><p><strong><span>Observability:</span></strong><span> Make job execution and system health visible.</span></p></li><li><p><strong><span>Scalability:</span></strong><span> Support multiple application and worker instances.</span></p></li><li><p><strong><span>Security:</span></strong><span> Enforce tenant isolation and secure authentication.</span></p></li><li><p><strong><span>Flexibility:</span></strong><span> Support immediate, delayed, and recurring execution.</span></p></li><li><p><strong><span>Resilience:</span></strong><span> Handle failures through configurable retry policies.</span></p></li><li><p><strong><span>Integration:</span></strong><span> Notify external applications through webhooks.</span></p></li></ol><div><hr></div><h2><span>2. Core Capabilities</span></h2><p><span>The platform is organised around the following capabilities.</span></p><h3><span>Job Management</span></h3><ul><li><p><span>Job submission through REST APIs.</span></p></li><li><p><span>Job retrieval and execution history.</span></p></li><li><p><span>Job cancellation where permitted.</span></p></li><li><p><span>Manual retry of eligible failed jobs.</span></p></li><li><p><span>Job priorities and execution timeouts.</span></p></li><li><p><span>Idempotency controls.</span></p></li></ul><h3><span>Execution Engine</span></h3><ul><li><p><span>Persistent background workers.</span></p></li><li><p><span>Safe job claiming across multiple workers.</span></p></li><li><p><span>Database-backed concurrency coordination.</span></p></li><li><p><span>Execution attempt tracking.</span></p></li><li><p><span>Lease management and recovery.</span></p></li><li><p><span>Registered handler execution.</span></p></li></ul><h3><span>Scheduling</span></h3><ul><li><p><span>Immediate execution.</span></p></li><li><p><span>Delayed execution.</span></p></li><li><p><span>One-time scheduled execution.</span></p></li><li><p><span>Recurring schedules.</span></p></li><li><p><span>Cron-based scheduling.</span></p></li><li><p><span>Timezone-aware execution.</span></p></li></ul><h3><span>Retry and Failure Management</span></h3><ul><li><p><span>Configurable retry policies.</span></p></li><li><p><span>Fixed and exponential backoff.</span></p></li><li><p><span>Optional jitter.</span></p></li><li><p><span>Maximum retry attempts.</span></p></li><li><p><span>Dead-letter handling.</span></p></li><li><p><span>Structured error information.</span></p></li></ul><h3><span>Webhooks</span></h3><ul><li><p><span>Job lifecycle event notifications.</span></p></li><li><p><span>Signed webhook requests.</span></p></li><li><p><span>Persistent delivery attempts.</span></p></li><li><p><span>Automatic delivery retries.</span></p></li><li><p><span>Delivery history.</span></p></li></ul><h3><span>Multi-Tenancy</span></h3><ul><li><p><span>Tenant identification and isolation.</span></p></li><li><p><span>Tenant-owned API keys.</span></p></li><li><p><span>Permission scopes.</span></p></li><li><p><span>Usage tracking.</span></p></li><li><p><span>Tenant-level limits and rate limiting.</span></p></li></ul><h3><span>Observability</span></h3><ul><li><p><span>Health checks.</span></p></li><li><p><span>Application metrics.</span></p></li><li><p><span>Structured logging.</span></p></li><li><p><span>Execution statistics.</span></p></li><li><p><span>Worker monitoring.</span></p></li></ul><div><hr></div><h2><span>3. Technology Stack</span></h2>
Area | Technology
-- | --
Language | Java 21 LTS
Backend Framework | Spring Boot 4.1.2
Security | Spring Security
Persistence | Spring Data JPA / Hibernate
Database | PostgreSQL
Database Migrations | Flyway
Build System | Maven
Infrastructure | Docker and Docker Compose
Integration Testing | Testcontainers
Monitoring | Spring Boot Actuator
Future Dashboard | Next.js and TypeScript

<div><hr></div><h2><span>12. Project Philosophy</span></h2><p><span>NEXUS CORE is being built with a simple principle:</span></p><p><strong><span>Build reliable infrastructure that developers can trust.</span></strong></p><p><span>Every implementation decision should contribute to reliability, security, maintainability, predictable behaviour, and a strong developer experience.</span></p><p><span>The objective is not to build the most complicated job-processing platform. It is to build a dependable one that can evolve as real usage and operational requirements grow.</span></p><div><hr></div><p><em><span>Maintained by TECHTUNE I.T. SOLUTIONS.</span></em></p><p><em><span>This handbook is a living document and should evolve alongside the project.</span></em></p></body></html><!--EndFragment-->
</body>
</html># NEXUS CORE | Project Handbook

> **A persistent, developer-first background job processing and automation platform.**

Welcome to the official NEXUS CORE project handbook.

NEXUS CORE is an infrastructure platform designed to help applications submit, schedule, execute, monitor, and manage background jobs through a reliable, centralized system.

The platform handles the operational responsibilities behind background processing, including durable job storage, execution coordination, retries, scheduling, failure recovery, and lifecycle notifications.

**The central idea:**

Submit a job. NEXUS CORE persists it, schedules it, executes it reliably, handles failures, and reports its outcome.

---

## 1. Project Overview

### What problem are we solving?

Modern applications frequently depend on background operations such as:

- Sending emails and notifications.
- Processing uploaded files.
- Generating reports and documents.
- Synchronizing external services.
- Processing payment-related follow-up tasks.
- Executing scheduled maintenance operations.
- Delivering webhook notifications.
- Running delayed and recurring tasks.

Building these capabilities independently across multiple applications creates duplicated engineering effort, inconsistent failure handling, operational complexity, and limited visibility.

NEXUS CORE aims to provide a reusable execution infrastructure that applications can integrate through APIs.

### Product objectives

NEXUS CORE is being developed around eight fundamental objectives:

1. **Reliability:** Persist jobs and their execution state.
2. **Simplicity:** Provide clear and predictable APIs.
3. **Observability:** Make job execution and system health visible.
4. **Scalability:** Support multiple application and worker instances.
5. **Security:** Enforce tenant isolation and secure authentication.
6. **Flexibility:** Support immediate, delayed, and recurring execution.
7. **Resilience:** Handle failures through configurable retry policies.
8. **Integration:** Notify external applications through webhooks.

---

## 2. Core Capabilities

The platform is organised around the following capabilities.

### Job Management
- Job submission through REST APIs.
- Job retrieval and execution history.
- Job cancellation where permitted.
- Manual retry of eligible failed jobs.
- Job priorities and execution timeouts.
- Idempotency controls.

### Execution Engine
- Persistent background workers.
- Safe job claiming across multiple workers.
- Database-backed concurrency coordination.
- Execution attempt tracking.
- Lease management and recovery.
- Registered handler execution.

### Scheduling
- Immediate execution.
- Delayed execution.
- One-time scheduled execution.
- Recurring schedules.
- Cron-based scheduling.
- Timezone-aware execution.

### Retry and Failure Management
- Configurable retry policies.
- Fixed and exponential backoff.
- Optional jitter.
- Maximum retry attempts.
- Dead-letter handling.
- Structured error information.

### Webhooks
- Job lifecycle event notifications.
- Signed webhook requests.
- Persistent delivery attempts.
- Automatic delivery retries.
- Delivery history.

### Multi-Tenancy
- Tenant identification and isolation.
- Tenant-owned API keys.
- Permission scopes.
- Usage tracking.
- Tenant-level limits and rate limiting.

### Observability
- Health checks.
- Application metrics.
- Structured logging.
- Execution statistics.
- Worker monitoring.

---

## 3. Technology Stack

| Area | Technology |
|---|---|
| Language | Java 21 LTS |
| Backend Framework | Spring Boot 4.1.2 |
| Security | Spring Security |
| Persistence | Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| Database Migrations | Flyway |
| Build System | Maven |
| Infrastructure | Docker and Docker Compose |
| Integration Testing | Testcontainers |
| Monitoring | Spring Boot Actuator |
| Future Dashboard | Next.js and TypeScript |

The technology stack may evolve as the project develops, but changes must be justified by actual requirements.

---

## 4. Architectural Principles

NEXUS CORE follows a modular monolith architecture.

The application will initially operate as one deployable backend with clearly separated internal modules.

### Core architectural decisions

- PostgreSQL is the primary durable source of truth.
- Redis, Kafka, RabbitMQ, and other message brokers are not initial requirements.
- Job execution follows at-least-once semantics.
- Idempotency is used to help applications safely handle repeated execution.
- PostgreSQL row-level locking coordinates concurrent workers.
- Webhook delivery uses a transactional outbox approach.
- Job handlers must be explicitly registered.
- Arbitrary user-provided code or shell execution is not permitted.
- Modules should remain independently understandable and maintainable.

### Important execution guarantee

NEXUS CORE does not promise exactly-once execution.

Distributed systems can experience interruptions at different points in an execution lifecycle. The platform therefore aims for at-least-once execution, supported by idempotency controls and durable state management.

---

## 5. Repository Structure

```text
nexus-core/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   ├── pom.xml
│   └── .env.example
│
├── dashboard/
│   └── (Future Next.js application)
│
├── infrastructure/
│   ├── docker-compose.yml
│   └── README.md
│
├── docs/
│   ├── PRODUCT_VISION.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── JOB_LIFECYCLE.md
│   ├── API_SPECIFICATION.md
│   ├── SECURITY_MODEL.md
│   ├── IMPLEMENTATION_ROADMAP.md
│   └── ARCHITECTURE_DECISIONS.md
│
└── .github/
    ├── ISSUE_TEMPLATE/
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
```

---

## 6. Development Roadmap

Development is organised into nine phases.

| Phase | Name | Status |
|---|---|---|
| 0 | Repository and Architecture Foundation | Completed |
| 1 | Core Domain and Persistence | Planned / In Progress |
| 2 | API and Authentication | Planned |
| 3 | Execution Engine | Planned |
| 4 | Scheduling and Retries | Planned |
| 5 | Webhook Infrastructure | Planned |
| 6 | Observability | Planned |
| 7 | Developer Dashboard | Planned |
| 8 | Production Readiness | Planned |

Each phase should have defined deliverables, acceptance criteria, testing requirements, and tracked GitHub issues.

The detailed roadmap is maintained in [`[docs/IMPLEMENTATION_ROADMAP.md](https://chatgpt.com/blob/main/docs/IMPLEMENTATION_ROADMAP.md)`](../blob/main/docs/IMPLEMENTATION_ROADMAP.md).

---

## 7. Development Standards

All development work should follow these standards:

### Code Quality
- Use package-by-feature organisation.
- Prefer constructor-based dependency injection.
- Use immutable DTOs where appropriate.
- Use Java records for suitable request and response objects.
- Keep classes focused and responsibilities clear.
- Avoid unnecessarily large services and controllers.
- Avoid circular dependencies.
- Never expose persistence entities directly through public APIs.

### Testing
- Write unit tests for business logic.
- Write integration tests for persistence and application interactions.
- Use Testcontainers for PostgreSQL integration tests.
- Test failure scenarios, concurrency, and recovery behaviour.
- Do not consider a feature complete until its relevant tests pass.

### Security
- Never commit credentials, API keys, tokens, or private configuration.
- Validate and authenticate all protected API requests.
- Enforce tenant ownership at every relevant access boundary.
- Store API keys securely using appropriate hashing.
- Avoid logging secrets or sensitive payload information.
- Treat external webhook destinations and payloads as untrusted input.

---

## 8. Git and Contribution Workflow

NEXUS CORE uses Conventional Commits.

Examples:

```text
feat: implement tenant domain model
fix: prevent duplicate job claiming
docs: update database design
test: add worker concurrency tests
refactor: separate job persistence logic
chore: update Maven dependencies
```

### Branching

Use descriptive branches:

```text
main
develop
feature/tenant-domain
feature/job-submission-api
fix/job-claiming-race
docs/update-api-specification
```

The `main` branch should contain stable, reviewed changes.

Development should take place on short-lived feature or fix branches, with changes integrated through pull requests.

### Pull Requests

Every pull request should:

- Explain the problem being solved.
- Describe the implementation.
- Reference related issues.
- Include relevant tests.
- Pass required CI checks.
- Include documentation changes where necessary.
- Avoid unrelated changes.

See [`[CONTRIBUTING.md](https://chatgpt.com/blob/main/CONTRIBUTING.md)`](../blob/main/CONTRIBUTING.md) for the complete contribution guidelines.

---

## 9. Quality and Release Management

A change should not be considered complete simply because the code compiles.

Before merging, relevant checks should include:

- Successful Maven build.
- Passing unit tests.
- Passing integration tests.
- Database migration verification where applicable.
- Security checks.
- Code quality checks.
- Documentation updates.

Releases should use semantic versioning where applicable:

```text
MAJOR.MINOR.PATCH

1.0.0
1.1.0
1.1.1
```

Release notes should document significant features, fixes, breaking changes, and migration considerations.

---

## 10. Project Governance

Project decisions should be documented and traceable.

### Architecture decisions

Significant architectural decisions should be recorded in `docs/ARCHITECTURE_DECISIONS.md` using Architecture Decision Records (ADRs).

### Feature proposals

New capabilities should be discussed through GitHub Issues before implementation.

### Bug reports

Bugs should be submitted using the repository's Bug Report template.

### Security vulnerabilities

Security vulnerabilities must be reported privately in accordance with [`[SECURITY.md](https://chatgpt.com/blob/main/SECURITY.md)`](../blob/main/SECURITY.md). Do not publish sensitive vulnerability details in public issues.

### Scope management

New dependencies, infrastructure services, and architectural changes must have a clear technical justification.

Avoid introducing complexity without a demonstrated need.

---

## 11. Official Project Resources

| Resource | Link |
|---|---|
| GitHub Repository | [[NEXUS CORE](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core) |
| Source Code | [[Browse Repository](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/tree/main)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/tree/main) |
| Technical Documentation | [[docs/](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/tree/main/docs)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/tree/main/docs) |
| Implementation [Roadmap](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/docs/IMPLEMENTATION_ROADMAP.md) | [Roadmap](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/docs/IMPLEMENTATION_ROADMAP.md) |
| Contribution Guidelines | [[CONTRIBUTING.md](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/CONTRIBUTING.md)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/CONTRIBUTING.md) |
| Security Policy | [[SECURITY.md](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/SECURITY.md)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/blob/main/SECURITY.md) |
| Issues | [[Report or Track Issues](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/issues)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/issues) |
| Discussions | [[GitHub Discussions](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/discussions)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/discussions) |
| Pull Requests | [[Review Contributions](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/pulls)](https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core/pulls) |

---

## 12. Project Philosophy

NEXUS CORE is being built with a simple principle:

**Build reliable infrastructure that developers can trust.**

Every implementation decision should contribute to reliability, security, maintainability, predictable behaviour, and a strong developer experience.

The objective is not to build the most complicated job-processing platform. It is to build a dependable one that can evolve as real usage and operational requirements grow.

---

*Maintained by TECHTUNE I.T. SOLUTIONS.*

*This handbook is a living document and will evolve alongside the project.*