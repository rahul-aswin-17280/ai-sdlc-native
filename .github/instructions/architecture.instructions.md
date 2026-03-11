---
description: "Clean Layered Architecture rules for Java modules. Auto-applied when writing, reviewing, or modifying any Java file."
applyTo: "**/*.java"
---
# Architecture Rules

version: "1.5"

## Pattern
Clean Layered Architecture per Module. Pure Java — no Spring, no Lombok, no JPA. Persistence via Prisma.

## Design Principles
- **SOLID:**
  - **S** — Single Responsibility: each class has one reason to change
  - **O** — Open/Closed: extend via interfaces, not modification
  - **L** — Liskov Substitution: implementations are substitutable for their interfaces
  - **I** — Interface Segregation: small, focused interfaces per concern
  - **D** — Dependency Inversion: depend on abstractions (interfaces), not concretions
- **DRY:** Do Not Repeat Yourself — shared code in common/
- **Builder Pattern:** all POJOs constructed via inner static Builder
- **Constructor Injection:** all dependencies injected via constructor, no DI framework
- **Repository Pattern:** persistence abstracted behind interface, backed by Prisma
- **Strategy Pattern:** validator and auth are pluggable strategies behind interfaces

## Layers (dependency flows inward only: impl → api → core → common)

### common/
Shared infrastructure used by every module.
- `com.edu.exceptions` — all global exception classes.
- `com.edu.common.config` — JacksonConfig.
- `com.edu.common.core` — LookupValue (shared value object used by any module).
- Generated ONCE — never regenerated per module.

### core/
Domain Entities and Value Objects. Pure Java — no Spring, no JPA.
- Builder pattern (inner static Builder). All fields private, getters only.
- Jackson annotations for JSON serialisation/deserialisation.
- May depend on common only.

### api/
Plain Java interfaces only:
- `{Entity}Repository` — persistence contract (Prisma-backed).
- `{Entity}API` — orchestration contract.
- `{Entity}Validator` — validation contract.
- `{Entity}Auth` — authorisation contract.
- Entity from core/ used directly — no DTOs.
- Every method signature includes `Long userId` as SECOND (last) parameter.
- May depend on core and common.

### impl/
Contains ALL implementations:
- `{Entity}APIImpl` — implements {Entity}API (orchestration: validate → auth → persist).
- `{Entity}ValidatorImpl` — implements {Entity}Validator (all validation + ID existence check).
- `{Entity}AuthImpl` — implements {Entity}Auth (authorisation checks).
- `{Entity}RepositoryImpl` — implements {Entity}Repository (Prisma-backed persistence).
- Constructor injection for all dependencies.
- Logging: ONLY on exception in catch block. No success/entry/pass loggers.
- May depend on api, core, and common.

## Dependency Rule
- Chain: `impl -> api -> core -> common`
- common has zero module-specific dependencies.
- core may only depend on common.
- api depends on core and common.
- impl depends on api, core, and common.
- Cross-module communication must only happen via the api layer of the target module.
- ValidatorImpl, AuthImpl, RepositoryImpl all live in impl/.

## Exception Ownership
Each layer throws its own typed exception. No catching/rethrowing between layers.
- **Validation layer:** `ValidationException` ONLY
- **Auth layer:** `UnAuthorizedException` ONLY
- **Persistence layer:** `DataAccessException` ONLY
- **Internal:** `InternalErrorException`
- All exceptions package: `com.edu.exceptions`
- Repository throws `DataAccessException` ONLY. ID existence is validated by the validation layer before any persistence call.
- `{Entity}Auth` throws `UnAuthorizedException` ONLY. It is invoked AFTER validation in the APIImpl flow.

## Folder Structure
- Global exceptions: `src/main/java/com/edu/exceptions/`
- Common: `src/main/java/com/edu/common/`
  - `config/` — JacksonConfig.java
  - `core/` — LookupValue.java (shared across all modules)
- Module pattern: `src/main/java/com/edu/<ModuleName>/`
  - `core/` — {Entity}.java
  - `api/` — {Entity}Repository.java, {Entity}API.java, {Entity}Validator.java, {Entity}Auth.java
  - `impl/` — {Entity}APIImpl.java, {Entity}ValidatorImpl.java, {Entity}AuthImpl.java, {Entity}RepositoryImpl.java
- Prisma: `prisma/schema.prisma`

## Naming Conventions
- Module name: PascalCase
- Entity class: PascalCase
- Table name: snake_case
- Package path: lowercase
- API interface: `<Entity>API`
- API impl: `<Entity>APIImpl`
- Repository interface: `<Entity>Repository`
- Repository impl: `<Entity>RepositoryImpl`
- Validator interface: `<Entity>Validator`
- Validator impl: `<Entity>ValidatorImpl`
- Auth interface: `<Entity>Auth`
- Auth impl: `<Entity>AuthImpl`
- Lookup value: `LookupValue`
- Jackson config: `JacksonConfig`

## Method Signature Rule
EVERY public method in API, Validator, Auth, and Repository interfaces MUST include `Long userId` as the SECOND (last) parameter. Domain argument comes first, userId comes after.

## Logging Rule
Log ONLY when an exception occurs — inside the catch block.
- Use `LOGGER.warning()` for known exceptions (Validation, Auth).
- Use `LOGGER.severe()` for unexpected exceptions.
- Do NOT log method entry, validation pass, auth pass, or save success.
- Logger is `java.util.logging.Logger` at class level.

## Module Definition
A module is a self-contained feature unit that encapsulates a single business concept. It owns its own data, exposes a defined interface via api/, and must not reach into another module's internals.

### Components
- **base_table:** Primary database table owning the module's core data.
- **dependency_tables:** Lookup or reference tables the module relies on.
- **join_information:** Relationships to other module base tables via foreign-key joins.
  - Cardinality options: ONE_TO_ONE, ONE_TO_MANY, MANY_TO_ONE, MANY_TO_MANY
- **fields:** Named, typed attributes stored in the base table.

## Field Definition
A field is a named, typed attribute that belongs to a module.

### System-Managed Fields
Auto-added to every entity by the codegen agent. Never declared by the user. JSON property names are camelCase.

| Field | Column Type | Java Type | Prisma Type | JSON Property | Note |
|---|---|---|---|---|---|
| id | BIGINT AUTO_INCREMENT | Long | Int @id @default(autoincrement()) | id | Primary key, auto-incremented by DB |
| createdBy | BIGINT | Long | Int | createdBy | ID of the user who created the record — populated from userId parameter |
| modifiedBy | BIGINT | Long | Int | modifiedBy | ID of the user who last modified — populated from userId parameter |
| createdTime | TIMESTAMP | java.time.OffsetDateTime | DateTime @default(now()) | createdTime | Set once on creation |
| modifiedTime | TIMESTAMP | java.time.OffsetDateTime | DateTime @updatedAt | modifiedTime | Updated on every save |

## Supported Field Types

| Type | DB Column | Java Type | Prisma Type | JSON Property |
|---|---|---|---|---|
| SingleLine | VARCHAR(255) | String | String @db.VarChar(255) | camelCase field name |
| PrimaryKey | BIGINT AUTO_INCREMENT PRIMARY KEY | Long | Int @id @default(autoincrement()) | camelCase field name |
| Number | INT | int | Int | camelCase field name |
| TextArea | TEXT | String | String @db.Text | camelCase field name |
| Percent | INT | double | Float | camelCase field name |
| Decimal | DOUBLE | double | Float | camelCase field name |
| Date | DATE | java.time.LocalDate | DateTime @db.Date | camelCase field name (format: yyyy-MM-dd) |
| DateTime | TIMESTAMP | java.time.OffsetDateTime | DateTime | camelCase field name (format: yyyy-MM-dd'T'HH:mm:ssXXX) |
| Email | VARCHAR(100) | String | String @db.VarChar(100) | camelCase field name (validation: must match email format) |
| Phone | VARCHAR(100) | String | String @db.VarChar(100) | camelCase field name (validation: phone number format) |
| Url | VARCHAR(255) | String | String @db.VarChar(255) | camelCase field name (validation: valid URL format) |
| Boolean | TINYINT(1) DEFAULT 0 | boolean | Boolean @default(false) | camelCase field name |
| Lookup | BIGINT (FK) | LookupValue | Int | camelCase field name (LookupValue in com.edu.common.core) |
