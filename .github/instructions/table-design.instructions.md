---
description: "Database table and Prisma schema design rules. Use when designing database schemas or Prisma models."
---
# Table Design Rules — Prisma Schema Generation

version: "1.0"

This file defines HOW to generate Prisma schema files from the entity blueprint. Depends on architecture rules for field types and system fields.

## Prisma Datasource
```prisma
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```

## Prisma Generator
```prisma
generator client {
  provider = "prisma-client-java"
}
```

## Naming Conventions
- **Model name:** PascalCase — matches entity name (Task, User)
- **Table mapping:** snake_case — `@@map("task")`, `@@map("user")`
- **Column name:** camelCase — matches Java field name
- **Column mapping:** snake_case — `@map("created_by")`, `@map("due_date")`
- **Foreign key column:** `<relatedModel>Id` — e.g., `assigneeId`
- **Index name:** `idx_<table>_<column>`

## System Fields — Auto-added to Every Model
Do NOT duplicate field definitions — read from architecture rules. The Prisma types for each system field are defined there.

```prisma
id           Int      @id @default(autoincrement())
createdBy    Int      @map("created_by")
modifiedBy   Int      @map("modified_by")
createdTime  DateTime @default(now()) @map("created_time")
modifiedTime DateTime @updatedAt @map("modified_time")
```

## Field Type → Prisma Type Mapping

| Logical Type | Prisma Type |
|---|---|
| SingleLine | String @db.VarChar(255) |
| Number | Int |
| TextArea | String @db.Text |
| Percent | Float |
| Decimal | Float |
| Date | DateTime @db.Date |
| DateTime | DateTime |
| Email | String @db.VarChar(100) |
| Phone | String @db.VarChar(100) |
| Url | String @db.VarChar(255) |
| Boolean (default false) | Boolean @default(false) |
| Boolean (default true) | Boolean @default(true) |
| Lookup | Int |

## Model Generation Rules
For each entity in the blueprint, generate a Prisma model:
- Apply `@@map("<snake_case_table>")` to map to the DB table name.
- Apply `@map("<snake_case>")` to every camelCase column.
- Add system fields automatically.
- Add `@@index` directives for foreign keys and common search fields.

### Template
```prisma
model {Entity} {
  // System fields (auto-added)
  id           Int      @id @default(autoincrement())
  createdBy    Int      @map("created_by")
  modifiedBy   Int      @map("modified_by")
  createdTime  DateTime @default(now()) @map("created_time")
  modifiedTime DateTime @updatedAt @map("modified_time")

  // User-defined fields
  // <fieldName> <PrismaType> <optional_attributes> @map("<snake_case_name>")

  // Table mapping
  @@map("<snake_case_table_name>")

  // Indexes
  @@index([<foreign_key_columns>])
}
```

### Constraints
- **Required fields:** If a field has NOT_NULL constraint, it must NOT have `?` (optional) in Prisma. If a field is optional, add `?` after the Prisma type.
- **Unique fields:** If a field has UNIQUE constraint, add `@unique` attribute.
- **Default values:** Boolean default false → `@default(false)`. Boolean default true → `@default(true)`.

## Dependent Table Generation (MANDATORY)
A Prisma schema MUST contain a model definition for EVERY table the main entity references. Missing a model causes Prisma client generation to fail with an "unknown model" error.

### Tables to Include
1. **Main entity table** — from `blueprint.base_table`
2. **Lookup target tables** — from `blueprint.fields[*].lookup_target` when `logical_type == Lookup`. Even if the lookup target's own fields are not in the blueprint, generate a minimal model with system fields + back-reference relation.
3. **Relationship target tables** — from `blueprint.relationships[*].target_module`. Generate a model per target module. Include the back-reference relation field so both sides of `@relation` are satisfied.
4. **MANY_TO_MANY join tables** — from `blueprint.relationships` where `cardinality == MANY_TO_MANY`. Join table naming: `{SourceEntity}{TargetEntity}` (PascalCase, e.g. TaskTag). Join table contains system fields + two FK Int columns with `@relation` directives and `@@index` on both FK columns.

### Back-Reference Rule
Every `@relation` directive requires the referenced model to have a matching back-reference field. Always add the back-reference even if it is not explicitly declared in the blueprint.

## Relationship Rules

### ONE_TO_MANY
```prisma
// In parent model:
children {ChildModel}[]

// In child model:
parentId Int         @map("parent_id")
parent   {ParentModel} @relation(fields: [parentId], references: [id])
```

### MANY_TO_ONE
```prisma
// In child model:
parentId Int         @map("parent_id")
parent   {ParentModel} @relation(fields: [parentId], references: [id])
```

### ONE_TO_ONE
```prisma
// In model A:
modelBId Int?        @unique @map("model_b_id")
modelB   {ModelB}?   @relation(fields: [modelBId], references: [id])
```

## Index Rules
- Auto-index on: foreign key columns, fields with UNIQUE constraint.
- Add `@@index` for fields frequently used in queries (architect/planning agent determines which fields need indexes).

## Output
- Schema file: `prisma/schema.prisma`
- The generated Prisma schema is an INPUT to the codegen agent. The repository implementation (`{Entity}RepositoryImpl`) uses the Prisma Java client to execute queries based on this schema.
- Repository methods map to Prisma operations:
  - `get(id)` → `prisma.{entity}.findUnique(where: { id: id })`
  - `get(pred)` → `prisma.{entity}.findMany(where: { ... })`
  - `create` → `prisma.{entity}.create(data: { ... })`
  - `update` → `prisma.{entity}.update(where: { id: id }, data: { ... })`
  - `delete` → `prisma.{entity}.delete(where: { id: id })`

## Sample Output
For a Task entity with fields: subject (SingleLine, required), description (TextArea), dueDate (Date), isCompleted (Boolean, default false), priority (Number):

```prisma
model Task {
  id           Int      @id @default(autoincrement())
  createdBy    Int      @map("created_by")
  modifiedBy   Int      @map("modified_by")
  createdTime  DateTime @default(now()) @map("created_time")
  modifiedTime DateTime @updatedAt @map("modified_time")

  subject      String   @db.VarChar(255) @map("subject")
  description  String?  @db.Text @map("description")
  dueDate      DateTime? @db.Date @map("due_date")
  isCompleted  Boolean  @default(false) @map("is_completed")
  priority     Int?     @map("priority")

  @@map("task")
}
```
