## Improvement Opportunity

### Protect user data by stopping direct exposure of the `User` entity from the API

`UserController` currently returns the JPA `User` entity directly in multiple endpoints. The entity includes a `password` field, so this creates a realistic risk that sensitive data could be exposed in API responses.

### Why this is realistic

- `src/main/java/com/greencode/controller/UserController.java` returns `User` objects directly.
- `src/main/java/com/greencode/entity/User.java` contains a `password` property.
- The repository already has a `UserDto` class, which suggests the project intended to separate API responses from persistence models.
- The only test is a context-load test, so this behavior is not currently guarded by API tests.

### Recommended change

Refactor the user endpoints to use DTOs instead of returning the entity directly:

- Use `UserDto` for response payloads.
- Encode passwords before persistence and never include them in serialized responses.
- Add controller/service tests that assert password fields are not exposed.
- Review the README because it mentions a React frontend folder that is not present in this repository, which can confuse setup expectations.

### Expected benefit

This improves security immediately, reduces accidental data leakage, and makes the API contract safer for a future frontend to consume.
