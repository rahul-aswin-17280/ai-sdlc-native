---
description: >
  Generate a complete Pure Java SDLC module from a natural-language requirement.
  Runs the full pipeline: use case analysis → architecture → planning → code generation →
  test generation → DevOps bootstrap → review — all coordinated by the orchestrator agent.
agent: orchestrator
tools: [execute/runInTerminal, read, agent, edit/createDirectory, edit/createFile, edit/editFiles, edit/rename]
---

# Generate Module

Generate a complete Pure Java module from scratch.

## What You Need

Describe your feature requirement in plain English. Include:
- What the module/entity does
- The fields it should have (with types and constraints)
- Any relationships to other entities
- Any special validation or authorization rules

## Example

```
Create a Task module with fields: subject (required, max 255 chars),
description (optional, text area), dueDate (required, date),
isCompleted (boolean, default false), priority (number 1-5).
The task should be assigned to a User (lookup).
```

## What Gets Generated

The pipeline will produce:

### Documents
- **Use Case Document** — plain-language feature specification
- **Architecture Blueprint** — YAML module structure with fields, layers, classes
- **Architecture Decision Record (ADR)** — design rationale
- **Sprint Plan** — technical tasks and class design

### Code
- **Entity** (core/) — POJO with builder pattern, Jackson annotations
- **Interfaces** (api/) — Repository, API, Validator, Auth
- **Implementations** (impl/) — APIImpl, ValidatorImpl, AuthImpl, RepositoryImpl
- **Common** (common/) — JacksonConfig, LookupValue, global exceptions
- **Prisma Schema** (prisma/) — database model definition
- **Prisma Client Stubs** (impl/) — lightweight stubs for compilation

### Tests
- **JUnit 5 tests** — one test class per concrete production class
- **MainRunner.java** — pure Java integration test (no mocking, no HTTP)

### DevOps
- **pom.xml** — Maven project with all dependencies
- **run.sh** — single-command build script
- **.env** — database connection configuration

### Reports
- **Review Report** — code quality audit results
- **Test Report** — Surefire + MainRunner results
- **Context Document** — full module summary

## Pipeline Phases

1. **Discovery** → `@usecase` generates user stories
2. **Architecture** → `@architect` generates blueprint + ADR + Prisma schema
3. **Planning** → `@planning` generates sprint plan + class design
4. **Generation** → `@codegen` produces Java source, `@testgen` produces tests
5. **DevOps + Testor** → `@devops` bootstraps env, builds, tests
6. **Review** → `@review` audits all files (retry on rejection)
7. **Finalize** → Context document summarizing everything

## Tech Stack

- Java 17 (no Spring, no Lombok, no JPA)
- Clean Layered Architecture (common → core → api → impl)
- Prisma for persistence
- Jackson for JSON serialization
- JUnit 5 for testing
- Maven for build management
- MySQL 8.0 for database
