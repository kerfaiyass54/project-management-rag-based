# Project Management — RAG-Based Collaboration Platform

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://www.java.com/)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-RAG%20Infrastructure-005571?logo=elasticsearch&logoColor=white)](https://www.elastic.co/elasticsearch)

[![My Skills](https://skillicons.dev/icons?i=react,vite,java,spring,postgres,mongodb,elasticsearch,redis,keycloak,docker,git,github)](https://skillicons.dev)

A repository scaffold for a project-management platform with a planned RAG-oriented collaboration experience. The checked-in code currently contains a React/Vite starter UI, two Spring Boot service shells and a Docker Compose infrastructure stack for PostgreSQL, MongoDB, Elasticsearch, Redis and Keycloak.

> **Implementation status:** the infrastructure and service dependency foundations are present, but the current branch does not yet contain the complete project/team domain APIs, RAG ingestion pipeline, embedding generation, retrieval endpoints or a finished product UI. This README distinguishes implemented repository content from the architecture the dependencies are intended to support.

---

## 🎯 Intended Platform Scope

The project layout and service dependencies indicate two main bounded contexts:

- **Users & Skills Management (Service 1):** user/engineer profiles, skills, relational persistence, search/RAG storage and caching.
- **Teams & Projects Management (Service 3):** teams and project documents, MongoDB persistence, Elasticsearch search/RAG data, Redis cache, and calls to the users/skills service.
- **RAG-oriented UI:** a React frontend intended to become the collaboration and assistant experience.

The service POMs declare JWT resource-server security, data stores, REST clients, OpenFeign and Resilience4j dependencies. These dependencies establish the intended technical foundation; they do not mean the corresponding endpoints or workflows are already implemented.

## 🏗️ Intended Architecture

```mermaid
flowchart TD
  User[Project manager / engineer] --> UI[React + Vite UI]
  UI --> S1[Users & Skills Management]
  UI --> S3[Teams & Projects Management]
  S1 --> PG[(PostgreSQL)]
  S1 --> ES1[(Elasticsearch Users)]
  S1 --> Redis[(Redis)]
  S3 --> Mongo[(MongoDB)]
  S3 --> ES3[(Elasticsearch Teams)]
  S3 --> Redis
  S3 -->|OpenFeign / REST client| S1
  Keycloak[Keycloak] -->|JWT issuer| S1
  Keycloak -->|JWT issuer| S3
```

This is a target-level view based on the service dependencies and Compose comments. The current Java applications are bootstrap shells and their `application.properties` files only define application names.

## 🧩 Backend Service Foundations

### Service 1 — Users & Skills Management

Path: `users-skills-management/usersandskillsmanagement/`

- Java 21 and Spring Boot 4.1.1.
- Spring MVC, validation and Actuator.
- Spring Security OAuth2 resource-server dependencies for Keycloak JWT validation.
- Spring Data JPA and PostgreSQL for structured user/skill data.
- Elasticsearch for the planned search, RAG and conversation-history layer.
- Redis cache dependencies.
- REST client dependency for calling the Python assistant planned for this service.
- Testcontainers dependencies for PostgreSQL and Elasticsearch integration testing.

### Service 3 — Teams & Projects Management

Path: `teams-projects-management/management/`

- Java 21 and Spring Boot 4.1.1.
- Spring MVC, validation and Actuator.
- Spring Security OAuth2 resource-server dependencies.
- MongoDB for team/project documents.
- Elasticsearch for search, RAG and conversation history.
- Redis cache dependencies.
- OpenFeign for Service 1 communication.
- Resilience4j circuit breaker integration.
- Testcontainers dependencies for MongoDB and Elasticsearch.

Neither service currently has domain controllers, entities, repositories or application use cases in the checked-in source tree. Their current Java source contains the Spring Boot application entry points and generated context tests.

## 🎨 Frontend Foundation

Path: `pm-rag-ui/`

- React 19 and React DOM.
- Vite 8 development/build tooling.
- TypeScript.
- ESLint and React Hooks lint rules.
- Current `App.tsx` is the standard Vite/React starter screen with a counter and framework links.

The current frontend does not yet implement project dashboards, team workflows, chat, RAG search or API integration.

Run it:

```bash
cd pm-rag-ui
npm install
npm run dev
```

Build and lint:

```bash
npm run build
npm run lint
npm run preview
```

## 🗄️ Infrastructure

The root `docker-compose.yaml` is explicitly infrastructure-only. It does not build or launch the React app or the Spring Boot applications.

| Component | Host port | Planned use |
|---|---:|---|
| PostgreSQL 16 | 5450 | Users / skills relational store |
| pgAdmin | 5058 | PostgreSQL administration |
| MongoDB 7 | 27020 | Team / project document store |
| Elasticsearch Users | 9203 | User/skill search and RAG |
| Elasticsearch Teams | 9202 | Team/project search and RAG |
| Redis 7 | 6378 | Shared cache |
| Keycloak 26 | 8181 | Identity provider |

Start infrastructure:

```bash
docker compose up -d
docker compose ps
```

Stop the stack:

```bash
docker compose down
```

To remove persistent development data as well:

```bash
docker compose down -v
```

The Compose file currently uses simple development credentials and disables Elasticsearch security. Keep the stack bound to a trusted local development environment.

## 🚀 Getting Started

### Prerequisites

- Java 21
- Maven (or the checked-in Maven wrappers)
- Node.js compatible with Vite 8
- Docker Desktop / Docker Engine with Compose

### Start the infrastructure

Run `docker compose up -d` from the repository root.

### Start Service 1

```bash
cd users-skills-management/usersandskillsmanagement
./mvnw spring-boot:run
```

### Start Service 3

```bash
cd teams-projects-management/management
./mvnw spring-boot:run
```

### Start the UI

```bash
cd pm-rag-ui
npm install
npm run dev
```

The Spring Boot services need explicit database, Elasticsearch, Redis, Keycloak and inter-service configuration before they can provide meaningful domain functionality. Add those settings through environment variables or external configuration rather than hardcoding credentials.

## ⚙️ RAG Implementation Roadmap

The repository's dependencies suggest a future RAG workflow, but the following application-level capabilities still need implementation:

1. Define team, project, user and skill domain models and ownership rules.
2. Implement CRUD APIs and persistence adapters.
3. Define document ingestion and update/delete lifecycle.
4. Generate embeddings and define the vector mapping/index strategy.
5. Implement retrieval, filtering and context assembly.
6. Add the LLM provider abstraction and grounded response generation.
7. Persist conversations and associate them with authenticated users.
8. Add authorization checks, rate limits, audit logging and evaluation tests.
9. Connect the React UI to the backend APIs and assistant endpoints.

## 🧪 Testing & Quality

Each Spring Boot module includes a generated application context test and declares Testcontainers test dependencies. Add domain-level unit tests, API tests and real integration tests as features are implemented.

Frontend:

```bash
npm run lint
npm run build
```

Backend (run within each service):

```bash
./mvnw test
./mvnw verify
```

## 📁 Repository Structure

```text
project-management-rag-based/
├── docker-compose.yaml
├── pm-rag-ui/                              # React/Vite starter UI
├── users-skills-management/
│   └── usersandskillsmanagement/           # Spring Boot Service 1 shell
└── teams-projects-management/
    └── management/                         # Spring Boot Service 3 shell
```

## 🔐 Security Notes

- Use Keycloak-issued JWTs and validate issuer, audience and role claims in each API.
- Replace all Compose development passwords before shared use.
- Enable Elasticsearch authentication/TLS outside local development.
- Use least-privilege database accounts and network access.
- Do not store raw secrets in `application.properties`.
- Ensure RAG retrieval filters documents by the caller's authorization scope to prevent cross-project or cross-team data leakage.

## 🤝 Contributing

1. Work on one bounded context at a time.
2. Keep domain logic separate from persistence and transport layers.
3. Document service-to-service API contracts.
4. Add tests for authorization, tenancy boundaries and retrieval relevance.
5. Update this README as planned components become implemented.

---

**A foundation for a secure, searchable project-management platform with a future RAG assistant.**
