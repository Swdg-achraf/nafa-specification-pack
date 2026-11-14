# API Guidelines

- Base path: `/api/v1`.
- REST resource names are plural and stable; use HTTP methods according to semantics.
- Controllers are thin adapters and call application use cases.
- Use dedicated request/response DTOs; never expose JPA entities.
- Validate syntactic input with Bean Validation and enforce business invariants in domain/application code.
- Return a consistent error envelope containing a stable machine-readable code, safe message, optional field violations and correlation ID.
- Use `400` for malformed/invalid input, `401` unauthenticated, `403` unauthorized, `404` inaccessible/not found where appropriate, `409` state/concurrency conflict, and suitable `5xx` for unexpected server errors.
- Paginate collection endpoints; define stable sorting and maximum page size.
- Use idempotency keys for retryable commands where duplicate execution could cause duplicate bookings or financial operations.
- Document authentication, authorization, request/response schemas and error responses in OpenAPI.
- Do not expose internal provider responses, database details or sensitive location data.
