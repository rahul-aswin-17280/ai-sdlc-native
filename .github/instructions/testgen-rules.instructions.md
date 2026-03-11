---
description: "Test generation rules for JUnit test files. Auto-applied when generating or modifying Java test code."
applyTo: "src/test/java/**"
---
# Test Generation Rules

version: "1.0"

Depends on architecture rules (layers, naming, exception ownership) and codegen rules (method signatures, impl flows, reusable helpers). Defines HOW to write tests — NOT what the production code does. Pure Java — no Spring Test, no Mockito, no Lombok.

## Global Settings
- Framework: JUnit 5 (Jupiter)
- Style: plain Java
- Test output root: `src/test/java`
- One test class per production class: true
- No Spring Test, No Mockito, No Lombok
- Mocking strategy: manual stub — hand-written inner stub/fake classes

## Naming Conventions
- Test class: `{ProductionClass}Test`
- Test method prefix: `should`
- Display name: required — `@DisplayName` on every `@Test` method
- Stub class: `Fake{Interface}` — e.g. `Fake{Entity}Repository`, `Fake{Entity}Validator`

## Coverage Mandate
EVERY concrete production Java class found under `src/main/java` MUST have exactly one corresponding `*Test.java` file generated under `src/test/java` at the mirrored package path.

### Scan Rule
Walk every `.java` file under `src/main/java`. For each file, derive the expected test path:
1. Replace `src/main/java` → `src/test/java`
2. Append `Test` before `.java`
   - Example: `src/main/java/com/edu/{Entity}/core/{Entity}.java` → `src/test/java/com/edu/{Entity}/core/{Entity}Test.java`

### Skip Rules
- Skip interfaces: file declares `interface` keyword and no `class` keyword
- Skip abstract: file declares `abstract class` keyword
- Skip package-info: filename is `package-info.java`
- Skip module-info: filename is `module-info.java`

### Known Skip Examples
- `{Entity}API.java` → interface — skip
- `{Entity}Repository.java` → interface — skip
- `{Entity}Validator.java` → interface — skip
- `{Entity}Auth.java` → interface — skip
- `GlobalException.java` → abstract class — skip

### Known Generate Examples
- `{Entity}.java` → `{Entity}Test.java`
- `LookupValue.java` → `LookupValueTest.java`
- `JacksonConfig.java` → `JacksonConfigTest.java`
- `ValidationException.java` → `ValidationExceptionTest.java`
- `InvalidDataException.java` → `InvalidDataExceptionTest.java`
- `UnAuthorizedException.java` → `UnAuthorizedExceptionTest.java`
- `UnauthenticatedException.java` → `UnauthenticatedExceptionTest.java`
- `DataAccessException.java` → `DataAccessExceptionTest.java`
- `InternalErrorException.java` → `InternalErrorExceptionTest.java`
- `{Entity}ValidatorImpl.java` → `{Entity}ValidatorImplTest.java`
- `{Entity}AuthImpl.java` → `{Entity}AuthImplTest.java`
- `{Entity}RepositoryImpl.java` → `{Entity}RepositoryImplTest.java`
- `{Entity}APIImpl.java` → `{Entity}APIImplTest.java`

## Scenario Categories — MANDATORY in Every Generated Test Class

### Positive (Happy Path)
Valid inputs, expected successful outcomes. **At least 2 per public method.**

Examples:
- Build entity with all required fields → all getters return correct values
- `create()` with valid entity and userId → returns persisted entity with id set
- `get()` with existing id → returns Optional containing entity
- `update()` with valid patched entity → merged entity returned with modifiedTime updated
- `delete()` with existing id → completes without exception
- Serialise entity to JSON → JSON contains all `@JsonProperty` field names
- Deserialise valid JSON → entity fields populated correctly
- `validateCreate()` with fully populated entity → no exception thrown
- `authorizeCreate()` with non-null userId → no exception thrown
- Exception constructed with message → `getMessage()` returns that message

### Negative (Invalid Input)
Wrong, missing, or out-of-range values. MUST be rejected with the EXACT exception type declared in the architecture. **At least 1 per validation/auth rule.**

Examples:
- `create()` with null entity → `ValidationException`
- `create()` with null required field → `ValidationException` listing field name
- `create()` with blank required string field → `ValidationException`
- `create()` with SingleLine field > 255 chars → `ValidationException`
- `update()` with null entity id → `ValidationException`
- `update()` with non-existent id → `ValidationException`
- `delete()` with null id → `ValidationException`
- `get()` with null id → `ValidationException`
- `authorizeCreate()` with null userId → `UnAuthorizedException`
- `authorizeUpdate()` with null userId → `UnAuthorizedException`
- `authorizeDelete()` with null userId → `UnAuthorizedException`
- `authorizeGet()` with null userId → `UnAuthorizedException`
- repository `create()` when DB throws → `DataAccessException` (not raw)
- repository `get()` when DB throws → `DataAccessException`
- repository `update()` when DB throws → `DataAccessException`
- repository `delete()` when DB throws → `DataAccessException`
- APIImpl `create()` when validator throws → `ValidationException` rethrown as-is
- APIImpl `create()` when auth throws → `UnAuthorizedException` rethrown as-is
- APIImpl `create()` when repository throws RuntimeException → `InternalErrorException`

### Edge (Boundary & Corner Cases)
**At least 1 per operation.**

Examples:
- `update()` with only ONE non-null user field → all other fields preserved (PATCH)
- `get()` with unknown id → `Optional.empty()` (no exception from API layer)
- `delete()` then `get()` same id → `Optional.empty()`
- Deserialise JSON with unknown fields → no error (Jackson ignoreUnknown)
- Entity built with only required fields, optional fields null → no NullPointerException
- `ValidationException` with fieldErrors list → `getFieldErrors()` returns the list
- Exception errorCode → `getErrorCode()` returns declared constant
- LookupValue built with id only (no name) → `getName()` returns null, `getId()` correct
- Predicate `get()` matching nothing → empty list
- Predicate `get()` matching subset → only matching entities returned

## Forbidden Patterns
- PlaceholderTest — must be deleted and replaced, never shipped
- `assertTrue(true)` — meaningless assertion
- `assertNotNull(result)` alone — must also assert field values
- Mockito or any mocking framework — use hand-written Fake inner classes
- Skipping any concrete class — EVERY class must have a test file
- Test file with zero `@Test` methods
- Missing `@DisplayName` on any `@Test` method
- Hardcoded class list — must scan `src/main/java` dynamically

## Stub / Fake Rules
NEVER use Mockito or any mocking framework. Define simple inner static Fake classes that implement the interface directly. Fakes use in-memory state (`List`/`Map`) to simulate behaviour. Fakes can be configured per-test to throw or return specific values.

Example pattern:
```java
private static class Fake{Entity}Repository implements {Entity}Repository {
    private final java.util.Map<Long, {Entity}> store = new java.util.HashMap<>();
    private long nextId = 1;
    private boolean throwOnNext = false;

    void triggerError() { this.throwOnNext = true; }

    @Override
    public java.util.Optional<{Entity}> get(Long id, Long userId) {
        if (throwOnNext) throw new DataAccessException("Simulated DB error");
        return java.util.Optional.ofNullable(store.get(id));
    }
    // ... remaining methods
}
```

## Method Signature Rule
`Long userId` is the SECOND (last) parameter in every production method. Every test call MUST pass userId — never omit it. Use a fixed Long value (e.g. `1L`) for happy-path tests. Use `null` for unauthenticated/unauthorised tests.

## Test Class Structure
```java
@DisplayName("<ClassName> tests")
class <ClassName>Test {

    @BeforeEach
    void setUp() {
        // Instantiate class under test + fakes via constructor injection
    }

    // @Test methods...
}
```

## Coverage Rules — What MUST Be Tested Per Class Type

### Entity (`{Entity}`)
Builder POJO — focus on construction and JSON round-trip.
- `should build entity with all fields via builder`
- `should allow optional fields to be null`
- `should serialise to JSON with correct property names`
- `should deserialise from JSON correctly`
- `should expose system fields via getters`

### ValidatorImpl (`{Entity}ValidatorImpl`)
Dependencies: `{Entity}Repository` (injected as `Fake{Entity}Repository`). Test every reusable private helper indirectly via the public validate methods.

#### validateCreate
- Valid entity passes — no exception
- null entity → `ValidationException`
- Required (NOT_NULL) field is null → `ValidationException` with field name
- SingleLine/TextArea/Email/Phone/Url field blank → `ValidationException`
- SingleLine field > 255 chars → `ValidationException`
- Invalid email format (if entity has Email field) → `ValidationException`
- Invalid phone format (if entity has Phone field) → `ValidationException`
- Invalid URL format (if entity has Url field) → `ValidationException`

#### validateUpdate
- Valid entity with existing id passes
- `entity.getId() == null` → `ValidationException`
- `repo.get(id)` returns empty → `ValidationException("{Entity} not found")`
- Only non-null fields validated — null optional fields pass through (PATCH)

#### validateDelete
- Valid existing id passes
- null id → `ValidationException`
- `repo.get(id)` returns empty → `ValidationException`

### AuthImpl (`{Entity}AuthImpl`)
- `authorizeCreate` with non-null userId → no exception
- `authorizeCreate` with null userId → `UnAuthorizedException`
- `authorizeUpdate` with non-null userId → no exception
- `authorizeUpdate` with null userId → `UnAuthorizedException`
- `authorizeDelete` with non-null userId → no exception
- `authorizeDelete` with null userId → `UnAuthorizedException`
- `authorizeGet` with non-null userId → no exception
- `authorizeGet` with null userId → `UnAuthorizedException`

### APIImpl (`{Entity}APIImpl`)
Dependencies: `Fake{Entity}Repository`, `Fake{Entity}Validator`, `Fake{Entity}Auth`. Test the orchestration flow: validate → authorize → persist. Test the EXACT try-catch template.

#### create
- Valid entity + userId → system fields populated, returned entity has id
- Fake validator throws → `ValidationException` rethrown unchanged
- Fake auth throws → `UnAuthorizedException` rethrown unchanged
- Fake repository throws RuntimeException → `InternalErrorException`

#### get
- Existing id → Optional with entity
- Unknown id → `Optional.empty()` (no exception from API layer)
- Auth fails → `UnAuthorizedException` rethrown

#### update (PATCH)
- Entity with id + only non-null fields → merge applied, modifiedBy/modifiedTime updated
- Only one non-null field → all other fields preserved
- Validation fails → `ValidationException` rethrown
- Auth fails → `UnAuthorizedException` rethrown

#### delete
- Valid id → validator called, auth called, repository.delete called
- Validation fails → `ValidationException` rethrown
- Auth fails → `UnAuthorizedException` rethrown
- Unexpected error → `InternalErrorException`

### RepositoryImpl (`{Entity}RepositoryImpl`)
- Create: entity persisted, returned with auto-generated id
- Create DB error → `DataAccessException`
- Get by id found → Optional with entity
- Get by id not found → `Optional.empty()`
- Get DB error → `DataAccessException`
- Get by predicate matches → list returned
- Get by predicate no match → empty list
- Update: entity stored and returned
- Update DB error → `DataAccessException`
- Delete: entity removed, no exception
- Delete DB error → `DataAccessException`

## Try-Catch Contract
Mirrors the exact catch blocks in `{Entity}APIImpl`. Tests MUST verify:
1. **Known exception rethrown:** `ValidationException` and `UnAuthorizedException` are rethrown as-is — NOT wrapped
2. **Unexpected exception wrapped:** Any other Exception → wrapped in `InternalErrorException`
3. **Happy path:** No exception, result returned normally

## Execution Command
```bash
mvn --batch-mode test -Dmaven.test.failure.ignore=true
```
Run from project root. `-Dmaven.test.failure.ignore=true` ensures every test file runs even when some fail. Surefire XML is written for each class under `target/surefire-reports/TEST-*.xml`.
