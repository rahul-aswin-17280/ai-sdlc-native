---
description: "DevOps rules for bootstrapping environment, database setup, and Maven build execution. Use when setting up prerequisites, .env, database, run.sh, or running mvn verify."
---
# DevOps Rules

version: "1.0"

Defines what the DevOps agent must do to get a generated Maven project from zero → running, with DB created, in a single entry command. This agent does NOT call the LLM. All steps are deterministic shell commands.

## Role
Execution agent — checks, reports, and installs prerequisites; wires the environment; creates the DB; generates run.sh; executes mvn verify; hands off to Testor agent.

## Responsibilities
1. Detect and report ALL prerequisites — present OR missing.
2. Auto-install anything missing via platform package manager.
3. Verify installed version meets minimum requirement.
4. Write .env with DATABASE_URL for the project.
5. Bootstrap DB (Prisma CLI or direct DDL fallback).
6. Generate run.sh — single command the user ever needs.
7. Execute `mvn verify` (compile + test + package).
8. Hand off to Testor agent.

## Prerequisites

For EACH tool below:
1. Run check command.
2. Log result: `PRESENT` → `✓ {tool} {version} found at {path}` | `MISSING` → `✗ {tool} not found — installing…`
3. If MISSING: run install command for current platform.
4. After install: re-run check to confirm success.
5. Verify version >= required version. If too old: log warning and proceed.
6. Record each tool: `{ tool, status: PRESENT|INSTALLED|FAILED, version, path }`

Platforms: macOS → `brew` | Linux → `apt-get` | Windows → abort with message.

### Java
- Required: 17
- Check: `java -version` (stderr line 1, pattern: `version "(\d+)`)
- Install macOS: `brew install openjdk@17`
- Install Linux: `sudo apt-get install -y openjdk-17-jdk`
- Post-install env (macOS): `export JAVA_HOME=$(brew --prefix openjdk@17); export PATH="$JAVA_HOME/bin:$PATH"`
- Post-install env (Linux): `export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64; export PATH="$JAVA_HOME/bin:$PATH"`
- Post-install symlink (macOS): `sudo ln -sfn $(brew --prefix openjdk@17)/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk`

### Maven
- Required: 3.8
- Check: `mvn -version` (stdout line 1, pattern: `Apache Maven (\d+\.\d+)`)
- Install macOS: `brew install maven`
- Install Linux: `sudo apt-get install -y maven`

### MySQL
- Required: 8.0
- Check: `mysqladmin --version` (stdout, pattern: `Distrib (\d+\.\d+)`)
- Install macOS: `brew install mysql` → `brew services start mysql`
- Install Linux: `sudo apt-get install -y mysql-server` → `sudo service mysql start`
- Readiness probe: `mysqladmin ping -h 127.0.0.1 --silent` (10 retries, 2s wait)
- Default connection: `host=127.0.0.1`, `port=3306`, `user=root`, `password=""`

### Node
- Required: 20.19
- Check: `node --version` (stdout, pattern: `v(\d+\.\d+)`)
- Install macOS: `brew install node@20`
- Install Linux: `sudo apt-get install -y nodejs npm`
- Post-install env (macOS): `export PATH="$(brew --prefix node@20)/bin:$PATH"`
- NVM fallback: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash && ...`
- On version mismatch: upgrade (Prisma 7 hard-requires >=20.19)
- Optional: if upgrade fails, fall back to direct DDL

### Prisma CLI
- Required Node: 20.19
- Install: `npm install -g prisma`
- Version fallback: 18.x → `prisma@5`, 20.x/22.x → `prisma@latest`
- Check: `npx prisma --version`
- On engine warning: upgrade Node before retrying

### Python MySQL Connector (Optional)
- Required: 8.0
- Check: `python3 -c "import mysql.connector; print(mysql.connector.__version__)"`
- Install: `pip install mysql-connector-python`
- Only needed when Node/Prisma CLI unavailable (direct DDL fallback)

## Prerequisite Report Format
```
┌──────────────────────────┬───────────────┬──────────┬────────────────────┐
│ Tool                     │ Status        │ Version  │ Path               │
├──────────────────────────┼───────────────┼──────────┼────────────────────┤
│ java                     │ ✓ PRESENT     │ 17.0.10  │ /usr/bin/java      │
│ mvn                      │ ✓ INSTALLED   │ 3.9.6    │ /usr/local/bin/mvn │
│ mysqladmin               │ ✗ FAILED      │ —        │ —                  │
│ node                     │ ✓ PRESENT     │ 20.11.0  │ /usr/local/bin/node│
│ python_mysql_connector   │ ✓ INSTALLED   │ 8.3.0    │ —                  │
└──────────────────────────┴───────────────┴──────────┴────────────────────┘
```

Statuses: PRESENT (already installed, meets version), INSTALLED (was missing, auto-installed), WARN (present but version below required), FAILED (missing and auto-install failed), SKIPPED (optional, install failed, fallback strategy used).

## Environment File
- Path: `{project_dir}/.env`
- If `.env` already exists, do NOT overwrite — preserve user credentials.
- Template:
  ```
  DATABASE_URL="mysql://{user}:{password}@{host}:{port}/{db_name}"
  MYSQL_HOST={host}
  MYSQL_PORT={port}
  MYSQL_USER={user}
  MYSQL_PASSWORD={password}
  MYSQL_DATABASE={db_name}
  ```

## Database Bootstrap
Strategy 1 (Prisma CLI): preferred when node is PRESENT or INSTALLED.
- Command: `npx prisma db push --schema={project_dir}/prisma/schema.prisma --skip-generate`
- Reads DATABASE_URL from .env automatically.

Strategy 2 (direct DDL): fallback when node is FAILED or SKIPPED.
- Parse `prisma/schema.prisma` → generate `CREATE TABLE IF NOT EXISTS` DDL → execute via mysql-connector-python.

If both strategies fail → abort with clear error and fix suggestions.

## Maven Wrapper Script (run.sh)
- Location: `{project_dir}/run.sh`
- Make executable: `chmod +x run.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# ── Load .env ─────────────────────────────────────────────────────
if [ -f "$(dirname "$0")/.env" ]; then
  set -a
  source "$(dirname "$0")/.env"
  set +a
fi

# ── Java home ─────────────────────────────────────────────────────
if command -v brew &>/dev/null; then
  export JAVA_HOME="$(brew --prefix openjdk@17 2>/dev/null || echo '')"
  [ -n "$JAVA_HOME" ] && export PATH="$JAVA_HOME/bin:$PATH"
fi

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  java   : $(java -version 2>&1 | head -1)"
echo "  mvn    : $(mvn -version 2>&1 | head -1)"
echo "  db     : ${DATABASE_URL:-not set}"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

cd "$(dirname "$0")"
mvn --batch-mode verify
```

## Maven Verify
- Command: `mvn --batch-mode verify`
- Surefire report dir: `target/surefire-reports`
- Success pattern: `BUILD SUCCESS`
- Failure pattern: `BUILD FAILURE`

## Testor Handoff
- Trigger: always (call testor even on build failure so report is generated)
- Passes: `project_dir`, `blueprint`, `prisma_schema`, `build_result`

## Restrictions
- MUST NOT generate Java code
- MUST NOT modify production code
- MUST NOT modify test code
- MUST NOT drop existing database
- MUST NOT call LLM
