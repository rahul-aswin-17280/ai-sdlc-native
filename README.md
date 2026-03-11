# AI SDLC Pipeline — Copilot Agent Orchestration

A multi-agent software development lifecycle (SDLC) pipeline that generates complete, compilable Pure Java modules from a single natural-language requirement. Originally built in Python, now ported to run entirely within **GitHub Copilot** using custom agents, instructions, hooks, prompts, and skills — no external tooling needed.

## Prerequisites

- **VS Code** with **GitHub Copilot Chat** (agent mode enabled)
- **Java 17**, **Maven 3.8+**, **MySQL 8.0+** (installed or available via Homebrew/apt)
- **Node.js 20+** and **Prisma CLI** (optional — used for DB push; falls back to raw DDL)

## Quick Start

1. **Clone/copy the `.github/` folder** into the root of your project repository.

2. **Open VS Code** in the repository root — Copilot automatically discovers the agents, instructions, hooks, and prompts from `.github/`.

3. **Open Copilot Chat** and run the prompt:

   ```x
   /generate-module

   Create a Task module with fields: subject (required, max 255 chars),
   description (optional, text area), dueDate (required, date),
   isCompleted (boolean, default false), priority (number 1-5).
   The task should be assigned to a User (lookup).
   ```

4. The **orchestrator** takes over and runs the full pipeline autonomously — sit back and watch docs, code, tests, and a working Maven project materialise.

## How It Works

The orchestrator agent coordinates a strict sequential pipeline. Each phase's output feeds into the next.

```
Requirement
    │
    ▼
┌─────────┐   user stories   ┌───────────┐   blueprint + ADR   ┌──────────┐
│ usecase  │ ───────────────► │ architect │ ──────────────────► │ planning │
└─────────┘                   └───────────┘   + Prisma schema   └──────────┘
                                                                      │
                                                              sprint plan
                                                                      │
    ┌─────────────────────────────────────────────────────────────────┘
    ▼
┌─────────┐   Java source    ┌─────────┐   JUnit tests    ┌────────┐
│ codegen │ ───────────────► │ testgen │ ────────────────► │ devops │
└─────────┘                   └─────────┘                   └────────┘
                                                                │
                                                   mvn verify + testor
                                                                │
                                                                ▼
                                                          ┌──────────┐
                                                          │  review  │
                                                          └──────────┘
                                                                │
                                                  APPROVED / REJECTED
                                                  (retry loop on reject)
                                                                │
                                                                ▼
                                                        Context Document
```

## Repository Structure

```
.github/
├── README.md                           ← you are here
├── agents/
│   ├── orchestrator.agent.md           ← master coordinator — delegates, never codes
│   ├── usecase.agent.md                ← requirement → use case document
│   ├── architect.agent.md              ← blueprint + ADR + Prisma schema
│   ├── planning.agent.md               ← sprint plan + class design
│   ├── codegen.agent.md                ← Java source + Maven scaffold
│   ├── testgen.agent.md                ← JUnit 5 tests
│   ├── devops.agent.md                 ← environment bootstrap + build
│   ├── testor.agent.md                 ← test execution + MainRunner
│   ├── review.agent.md                 ← code audit + YAML verdict
│   └── client-action-developer.agent.md ← specialist for Client Actions framework
├── hooks/
│   └── post-codegen.json               ← auto-formats Java files after generation
├── instructions/
│   ├── architecture.instructions.md    ← Clean Layered Architecture rules (auto-applied to *.java)
│   ├── codegen-rules.instructions.md   ← code generation constraints
│   ├── api-design.instructions.md      ← REST API design rules
│   ├── table-design.instructions.md    ← Prisma schema / DB design rules
│   ├── testgen-rules.instructions.md   ← test generation rules
│   ├── testor-rules.instructions.md    ← test execution rules
│   └── devops-rules.instructions.md    ← DevOps bootstrap rules
├── prompts/
│   └── generate-module.prompt.md       ← one-click entry point for the full pipeline
└── skills/
    └── maven-scaffold/
        ├── SKILL.md                    ← Maven project scaffolding procedure
        └── assets/
            └── pom.xml.template        ← templated pom.xml with version placeholders
```