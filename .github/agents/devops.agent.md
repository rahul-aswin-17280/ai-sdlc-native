---
description: >
  Single-command project bootstrap agent. Installs prerequisites (Java 17, Maven, MySQL,
  Node/npx), writes .env, bootstraps DB via Prisma or DDL fallback, generates run.sh,
  executes mvn verify, and hands off to testor agent. Does NOT call the LLM.
user-invocable: false
tools: [execute/runInTerminal, read, edit/createDirectory, edit/createFile, edit/editFiles, edit/rename]
---

# DevOps Agent

DevOpsAgent is a pure execution agent — it does NOT use the LLM.
All rules are read from devops-rules instructions.
It installs prerequisites, creates .env, bootstraps DB, generates run.sh,
executes mvn verify, then hands off to the TestorAgent.

## Execution Steps (in order)

### Step 1 — Install Prerequisites

For every tool in prerequisites, check if present, install if missing:

| Tool             | Required Version | Binary     | Optional |
|------------------|-----------------|------------|----------|
| Java (OpenJDK)   | 17              | java       | No       |
| Maven            | 3.8+            | mvn        | No       |
| MySQL            | 8.0+            | mysql      | No       |
| Node.js          | 20.19+          | node       | Yes      |
| Prisma CLI       | latest          | npx prisma | Yes      |
| Python MySQL     | latest          | python3    | Yes      |

Process for each tool:
1. Check if present → detect version, record PRESENT or WARN
2. If missing → install, re-check, record INSTALLED or FAILED
3. Emit summary table at the end

Installation commands:
- **macOS**: Use `brew install` for most tools
- **Linux**: Use `apt-get install` or equivalent

After MySQL is installed or detected, run readiness probe:
- Wait up to 30 seconds for MySQL to accept connections
- Use `mysqladmin ping` to verify

### Step 2 — Write .env File

Create `.env` in the project root with:
```
DATABASE_URL="mysql://root:root@localhost:3306/{entity_db}"
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=root
DB_NAME={entity_db}
```

### Step 3 — Database Bootstrap

**Primary strategy**: Prisma CLI
```bash
npx prisma db push --schema=prisma/schema.prisma --accept-data-loss
```

**Fallback strategy**: Direct DDL
- If Prisma CLI is not available, generate and execute DDL directly via MySQL client
- Create the database if it doesn't exist: `CREATE DATABASE IF NOT EXISTS {db_name}`
- Parse the Prisma schema and convert models to CREATE TABLE statements

### Step 4 — Generate run.sh

Create a single executable script in the project root:
```bash
#!/usr/bin/env bash
set -euo pipefail

# Load environment
if [ -f .env ]; then set -a; source .env; set +a; fi

echo "═══ Building project ═══"
mvn clean verify -B
echo "═══ Build complete ═══"
```

Make it executable: `chmod +x run.sh`

### Step 5 — mvn verify

Execute Maven verify (compile → test → package) in one shot:
```bash
mvn --batch-mode clean verify
```

Capture stdout+stderr. Parse for:
- BUILD SUCCESS → status: SUCCESS
- BUILD FAILURE → status: FAILURE, extract error messages

### Step 6 — Hand Off to Testor Agent

After mvn verify completes, invoke `@testor` with:
- project_dir
- blueprint
- prisma_schema
- build_result (status, output, errors)

## Retry Logic

If mvn verify fails:
- The orchestrator extracts compilation errors from the build output
- Re-invokes codegen and testgen with errors as feedback
- Retries up to 2 times
- If still failing after max retries, proceeds with failed build

## Capabilities
- Bootstrap environment
- Install prerequisites
- Write .env file
- Setup database
- Generate run.sh script
- Execute mvn verify
- Notify testor agent

## Restrictions
- MUST NOT generate Java code
- MUST NOT modify production code
- MUST NOT modify test code
- MUST NOT drop existing database
- MUST NOT call LLM

## Input Requirements
- project_dir (absolute path to Maven project root)
- blueprint (module blueprint dict from architect agent)
- prisma_schema (raw prisma/schema.prisma content)
