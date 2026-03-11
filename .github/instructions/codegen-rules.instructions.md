---
description: "Code generation rules for Java source files. Auto-applied when generating or modifying production Java code."
applyTo: "src/main/java/**"
---
# Code Generation Rules

version: "1.6"

Dependent on architecture rules — reads field types, system fields, and layer rules from there. This file only defines HOW to generate, not WHAT the architecture is. Pure Java — no Spring, no Lombok, no JPA.

## Global Settings
- Java 17
- Base package: `com.edu`
- Language style: pure Java
- Persistence: Prisma
- Serialization: Jackson
- Construction pattern: Builder
- Nullability: explicit

## Maven / Dependency Versions (Single Source of Truth)
- Jackson: `2.17.1`
- JUnit: `5.10.2`
- Maven Compiler Plugin: `3.13.0`
- Maven Surefire Plugin: `3.2.5`

## Method Signature Rule
EVERY public method in `{Entity}API`, `{Entity}Validator`, `{Entity}Auth`, and `{Entity}Repository` MUST include `Long userId` as the SECOND (last) parameter.

Examples:
```java
create({Entity} entity, Long userId)
get(Long id, Long userId)
update({Entity} entity, Long userId)
delete(Long id, Long userId)
validateCreate({Entity} entity, Long userId)
authorizeCreate({Entity} entity, Long userId)
```

## Logging Rule
Log ONLY when an exception occurs — inside the catch block.
- Use `LOGGER.warning()` for known exceptions (Validation, Auth).
- Use `LOGGER.severe()` for unexpected exceptions.
- Do NOT log method entry, validation pass, auth pass, or save success.

## Forbidden
- No Spring annotations (`@Service`, `@Autowired`, `@Component`, etc.)
- No Lombok (`@Data`, `@Builder`, `@Getter`, etc.)
- No JPA annotations (`@Entity`, `@Column`, `@Id`, etc.)
- No setter methods — use Builder pattern exclusively
- No field injection — constructor injection only
- Java has NO `namespace` keyword. Never write "namespace" in Java code.

## common/ — Generated ONCE Before Any Module

### JacksonConfig
- File: `src/main/java/com/edu/common/config/JacksonConfig.java`
- Package: `com.edu.common.config`
- Style: plain Java class
- ObjectMapper settings:
  - `FAIL_ON_UNKNOWN_PROPERTIES`: false
  - `WRITE_DATES_AS_TIMESTAMPS`: false
  - `WRITE_NULL_MAP_VALUES`: false
  - `ADJUST_DATES_TO_CONTEXT_TIME_ZONE`: false
- Modules registered: `com.fasterxml.jackson.datatype.jsr310.JavaTimeModule`
- Date format: `yyyy-MM-dd'T'HH:mm:ssXXX`
- Generate static `INSTANCE` and `build()` method

### LookupValue
- File: `src/main/java/com/edu/common/core/LookupValue.java`
- Package: `com.edu.common.core`
- Style: builder POJO
- Shared across ALL modules — NOT per-module.
- Fields: `id` (Long), `name` (String)
- Generate builder, getters, Jackson annotations (`@JsonProperty("id")`, `@JsonProperty("name")`)

### Global Exceptions
Package: `com.edu.exceptions`. All exceptions are global — no module-scoped exceptions.

| Class | Extends | Error Code | Description | Constructors |
|---|---|---|---|---|
| GlobalException | RuntimeException | — | Abstract base for all application exceptions | `(String errorCode, String message)`, `(String errorCode, String message, List<String> fieldErrors)` |
| ValidationException | GlobalException | VALIDATION_ERROR | Thrown by validation layer | `(String message)`, `(String message, List<String> fieldErrors)` |
| InvalidDataException | GlobalException | INVALID_DATA | Thrown when incoming data is missing/malformed | `(String message)`, `(String message, List<String> fieldErrors)` |
| UnauthenticatedException | GlobalException | UNAUTHENTICATED | Thrown when no valid identity/session is present | `(String message)` |
| UnAuthorizedException | GlobalException | UNAUTHORIZED | Thrown by {Entity}Auth layer | `(String message)` |
| EntityNotFoundException | GlobalException | NOT_FOUND | Thrown by validation layer when entity ID does not exist | `(String message)` |
| DataAccessException | GlobalException | DATA_ACCESS_ERROR | Thrown by repository layer ONLY | `(String message)`, `(String message, Throwable cause)` |
| InternalErrorException | GlobalException | INTERNAL_ERROR | Thrown for unexpected system failures | `(String message)`, `(String message, Throwable cause)` |
| ErrorResponse | — (plain POJO) | — | Standard JSON error payload | Builder + fields: `status` (int), `errorCode` (String), `message` (String), `errors` (List<String>), `timestamp` (OffsetDateTime) |

## core/ Layer — Entity Generation
- Style: builder POJO with inner static Builder
- Builder class name: `Builder`
- Build method: `build()`
- **`from()` method** (MANDATORY):
  - Signature: `public Builder from({Entity} source)`
  - Copies ALL fields from source entity into the builder. Returns Builder for chaining.
  - Used in APIImpl for PATCH updates: `{Entity}.builder().from(existing).modifiedBy(userId).modifiedTime(now).build()`
- System fields read from architecture rules.
- `LookupValue` imported from `com.edu.common.core.LookupValue`.

### Jackson Annotations
- Class level: `@JsonIgnoreProperties(ignoreUnknown = true)`
- Every field: `@JsonProperty("<camelCaseFieldName>")`
- Date fields: `@JsonFormat(pattern = "yyyy-MM-dd")`
- DateTime fields: `@JsonFormat(pattern = "yyyy-MM-dd'T'HH:mm:ssXXX")`

### Field Type Mapping
| Type | Java Type | JSON Annotation |
|---|---|---|
| SingleLine | String | `@JsonProperty("<f>")` |
| Number | int | `@JsonProperty("<f>")` |
| TextArea | String | `@JsonProperty("<f>")` |
| Percent | double | `@JsonProperty("<f>")` |
| Decimal | double | `@JsonProperty("<f>")` |
| Date | java.time.LocalDate | `@JsonProperty("<f>") @JsonFormat(shape=STRING, pattern="yyyy-MM-dd")` |
| DateTime | java.time.OffsetDateTime | `@JsonProperty("<f>") @JsonFormat(shape=STRING, pattern="yyyy-MM-dd'T'HH:mm:ssXXX")` |
| Email | String | `@JsonProperty("<f>")` |
| Phone | String | `@JsonProperty("<f>")` |
| Url | String | `@JsonProperty("<f>")` |
| Boolean | boolean | `@JsonProperty("<f>")` |
| Lookup | LookupValue | `@JsonProperty("<f>")` (import: com.edu.common.core.LookupValue) |

- Generate getters: true
- Generate setters: false
- Generate equals/hashCode: true
- Generate toString: true

### JSON Utility Methods
```java
public String toJson() throws com.fasterxml.jackson.core.JsonProcessingException {
    return JacksonConfig.INSTANCE.writeValueAsString(this);
}

public static <T> T fromJson(String json, Class<T> clazz) throws com.fasterxml.jackson.core.JsonProcessingException {
    return JacksonConfig.INSTANCE.readValue(json, clazz);
}
```

## api/ Layer — Interfaces Only
Long userId is SECOND (last) param in every method.

### Repository Interface
- Style: plain Java interface
- Class name: `{Entity}Repository`
- Throws only: `DataAccessException`
- Persistence layer — DB operations via Prisma client ONLY. Does NOT check if ID exists — that is validation's job.
- Method signatures:
  ```java
  java.util.Optional<{Entity}> get(Long id, Long userId)
  java.util.List<{Entity}> get(java.util.function.Predicate<{Entity}> predicate, Long userId)
  {Entity} create({Entity} entity, Long userId)
  {Entity} update({Entity} entity, Long userId)
  void delete(Long id, Long userId)
  ```

### API Interface
- Class name: `{Entity}API`
- Orchestration contract. Flow: validate → authorize → persist.
- Operations:
  - `{Entity} create({Entity} entity, Long userId)`
  - `java.util.Optional<{Entity}> get(Long id, Long userId)`
  - `java.util.List<{Entity}> get(java.util.function.Predicate<{Entity}> predicate, Long userId)`
  - `{Entity} update({Entity} entity, Long userId)` — Entity contains id. PATCH — only non-null fields applied.
  - `void delete(Long id, Long userId)` — Hard delete.

### Validator Interface
- Class name: `{Entity}Validator`
- Throws only: `ValidationException`
- Methods: `validateCreate`, `validateUpdate`, `validateDelete`

### Auth Interface
- Class name: `{Entity}Auth`
- Throws only: `UnAuthorizedException`
- Invoked AFTER validation in APIImpl.
- Methods: `authorizeCreate`, `authorizeUpdate`, `authorizeDelete`, `authorizeGet`

### DTOs
- No request DTOs: `generate: false`
- No response DTOs: `generate: false`

## impl/ Layer — All Implementations

### {Entity}APIImpl
- Implements: `{Entity}API`
- Injection: constructor
- Dependencies: `{Entity}Repository`, `{Entity}Validator`, `{Entity}Auth`
- Logger: `private static final java.util.logging.Logger LOGGER = java.util.logging.Logger.getLogger(<ClassName>.class.getName())`
- Log only on exception: true

**EVERY method in {Entity}APIImpl MUST follow this exact structure:**
```java
public {ReturnType} {methodName}({DomainParam} param, Long userId) {
    try {
        // 1. Invoke validation
        validator.validate{Operation}(param, userId);

        // 2. Invoke authorisation
        auth.authorize{Operation}(param, userId);

        // 3. Invoke repository / construct entity
        ...

        // 4. Return result
        return result;

    } catch (ValidationException | UnAuthorizedException e) {
        LOGGER.warning("{Entity} {operation} failed: " + e.getMessage());
        throw e;
    } catch (Exception e) {
        LOGGER.severe("{Entity} {operation} failed unexpectedly: " + e.getMessage());
        throw new InternalErrorException("{Entity} {operation} failed: " + e.getMessage(), e);
    }
}
```

#### Create Flow
1. `validator.validateCreate(entity, userId)`
2. `auth.authorizeCreate(entity, userId)`
3. Rebuild entity via builder with system fields: `createdBy = userId`, `modifiedBy = userId`, `createdTime = OffsetDateTime.now()`, `modifiedTime = OffsetDateTime.now()`.
4. `return repository.create(populatedEntity, userId)`

#### Get Flow
1. `auth.authorizeGet(id, userId)`
2. `return repository.get(id, userId)`

#### GetAll Flow
1. `return repository.get(predicate, userId)`

#### Update Flow (PATCH)
Entity contains id. Only non-null fields applied.
1. `validator.validateUpdate(entity, userId)`
2. `auth.authorizeUpdate(entity, userId)`
3. `repository.get(entity.getId(), userId)` — fetch existing
4. Rebuild existing entity via builder, overwriting only non-null fields from incoming entity. Set `modifiedBy = userId`, `modifiedTime = now()`.
5. `return repository.update(mergedEntity, userId)`

#### Delete Flow
1. `validator.validateDelete(id, userId)`
2. `auth.authorizeDelete(id, userId)`
3. `repository.delete(id, userId)`

### {Entity}AuthImpl
- Implements: `{Entity}Auth`
- Package location: impl
- Throws only: `UnAuthorizedException`
- Constructor injection.
- Methods check `userId == null` → throw `UnAuthorizedException`

### {Entity}ValidatorImpl
- Implements: `{Entity}Validator`
- Package location: impl
- Receives `{Entity}Repository` via constructor injection to check ID existence.
- MUST NOT duplicate validation snippets. Extract reusable private helpers.
- Throws only: `ValidationException`

#### Reusable Helpers (MANDATORY — define ONCE, call from every validate method)
- `private void requireNotNull(Object value, String fieldName, List<String> errors)`
- `private void requireNotBlank(String value, String fieldName, List<String> errors)`
- `private void requireMaxLength(String value, String fieldName, int max, List<String> errors)`
- `private void requireValidEmail(String value, String fieldName, List<String> errors)`
- `private void requireValidPhone(String value, String fieldName, List<String> errors)`
- `private void requireValidUrl(String value, String fieldName, List<String> errors)`
- `private void requireEntityExists(Long id, Long userId)`
- `private void throwIfErrors(List<String> errors, String operation)`

#### Regex Constants
- `EMAIL_REGEX`: `"^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$"`
- `PHONE_REGEX`: `"^\\+?[0-9\\-\\s()]{7,20}$"`
- `URL_REGEX`: `"^https?://.*"`

#### Method Bodies
- `validateCreate`: Collect errors in `List<String>`. Call reusable helpers. `throwIfErrors` at end.
- `validateUpdate`: Check entity ID not null, check entity exists via `requireEntityExists`, validate non-null fields.
- `validateDelete`: Check ID not null, check entity exists via `requireEntityExists`.

### {Entity}RepositoryImpl
- Implements: `{Entity}Repository`
- Prisma-backed persistence. Throws `DataAccessException` ONLY.

### Prisma Client Stubs
Since there is no official Prisma Java client library, generate lightweight stub classes:
- `{Entity}PrismaClient` in impl/ — extends a base PrismaClient stub
- Any delegate, Where, Include, or filter classes RepositoryImpl imports
- Each stub class goes in its OWN separate .java file with proper package
- Stubs use dummy/placeholder method bodies (return null, empty list, etc.)
- RepositoryImpl MUST compile against these stubs without errors

## Output Format
Every generated .java file MUST be valid, compilable Java 17. If you reference a class, that class MUST exist as a generated file.
