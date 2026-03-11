---
description: "Testor rules for test execution validation, Surefire parsing, and MainRunner generation. Use when validating test execution after mvn verify."
---
# Testor Rules

version: "1.0"

Defines what the Testor agent does AFTER DevOps agent has installed prerequisites, bootstrapped DB + tables, and run mvn verify. Testor agent knows NOTHING about architecture rules, codegen rules, or testgen rules. Its only domain knowledge source is the feature context document.

## Role
Execution agent with LLM — calls the LLM once to generate MainRunner.java from the feature context document. All other steps are pure shell execution.

## Responsibilities
1. Parse Surefire XML reports (JUnit results from mvn verify)
2. Read the feature context document (`context/<entity>/<entity>-context.md`)
3. Ask LLM to generate a MainRunner.java that directly invokes production code
4. Compile MainRunner.java against the project JAR (`javac`)
5. Run MainRunner (`java -cp ...`)
6. Capture stdout, parse PASS/FAIL lines, write reports

## Test Execution Command
```bash
mvn --batch-mode test -Dmaven.test.failure.ignore=true
```
Run from project root. `-Dmaven.test.failure.ignore=true` ensures every test file runs even when some fail. Complete Surefire XML is written for every class.

- Working directory: `{project_dir}`
- Report directory: `target/surefire-reports`
- Report pattern: `TEST-*.xml`

## Coverage Enforcement
Before running tests, scan `src/main/java` for all concrete classes. For every concrete class, a corresponding `*Test.java` MUST exist in `src/test/java` at the mirrored package path. If any concrete class is missing a test file, add a fix_request targeting testgen agent.

- Skip interfaces: true
- Skip abstract: true
- Fix request target: testgen agent
- Fix request message: `Missing test file for {ClassName} — testgen agent must generate {ClassName}Test.java`

## Surefire Report Parsing
- Report dir: `target/surefire-reports`
- XML pattern: `TEST-*.xml`
- Parse every `TEST-*.xml` file to extract per-suite counts and failure details.
- Collect first 5 lines of each stack trace.

## MainRunner Generation
LLM reads the feature context document and generates MainRunner.java.

- Output file: `src/test/java/MainRunner.java`
- Package: (none — default package, no package declaration)

### Result Line Formats
- Success: `[PASS] <scenario_name>`
- Failure: `[FAIL] <scenario_name>: <error_message>`
- Error: `[ERROR] <scenario_name>: <exception>`

### Scenario Categories
| Scenario | Description |
|---|---|
| valid_create | Create entity with all required fields populated |
| valid_get | Retrieve entity created in previous step by id |
| valid_update | Update one field of created entity (PATCH — only one field) |
| valid_delete | Delete entity and verify it is gone |
| invalid_create_missing_required | Create with required field null → expect ValidationException |
| invalid_update_missing_id | Update with entity.id == null → expect ValidationException |
| invalid_delete_missing_id | Delete with id == null → expect ValidationException |
| unauthorized_null_userid | Any operation with userId == null → expect UnAuthorizedException |

### Compile and Run Commands
```bash
# Compile
javac -cp target/classes:target/dependency/* -d target/test-runner src/test/java/MainRunner.java

# Run
java -cp target/classes:target/dependency/*:target/test-runner MainRunner
```

## Reports
- Output dir: `{project_dir}/context/{entity}`
- YAML file: `test-report.yaml`
- Markdown file: `test-report.md`
- Sections:
  1. `# Test Report: {entity}`
  2. `## Build Status (from DevOps agent)`
  3. `## JUnit Test Summary (Surefire XML)`
  4. `## JUnit Test Suites`
  5. `## Main Runner Scenarios`
  6. `## Fix Requests`

## Fix Request Routing
| Issue | Target Agent |
|---|---|
| JUnit failure | testgen agent |
| MainRunner FAIL | codegen agent |
| MainRunner ERROR | codegen agent |
| Compile error | codegen agent |

## Restrictions
- MUST NOT modify production code
- MUST NOT modify test code
- MUST NOT modify architecture
- MUST NOT use HTTP to test API
- MUST NOT use mocking frameworks
- MUST NOT know architecture rules
- MUST NOT know codegen rules
- MUST NOT know testgen rules
- MUST NOT install prerequisites
- MUST NOT create database
