# API Documentation

## API overview
- Base URL (non-secret): `[DEV_BASE_URL]`
- Authentication: `[METHOD]`
- API version: `[VERSION]`
- Documentation source: `[LINK]`
- Timeout policy: `[POLICY]`

Do not commit access tokens, client secrets, passwords, private keys or real user data.

## Endpoint catalogue
| ID | Method | Endpoint | Purpose | Auth | Status |
|---|---|---|---|---|---|
| API-001 | `[GET/POST/...]` | `[PATH]` | `[PURPOSE]` | `[YES/NO]` | Not integrated |

## Endpoint specification template
### API-001 — `[ENDPOINT NAME]`
- Method:
- Path:
- Authentication:
- Required headers:
- Path/query parameters:
- Request body:
- Success response:
- Error responses:
- Pagination:
- Rate limits:
- Idempotency:
- Timeout:
- Related feature:

#### Request example
```json
{
  "example": "[Use synthetic data only]"
}
```

#### Response example
```json
{
  "success": true,
  "data": {}
}
```

Replace examples with verified contracts. These examples are placeholders, not a real API specification.

## Error handling
Map server and transport errors into consistent app-level outcomes. Preserve useful error context without exposing secrets or internal stack traces to end users.

| Condition | App behavior | Retry? |
|---|---|---|
| No network | Show offline state | Yes, when online |
| Timeout | Explain and allow retry | Usually |
| Unauthorized | Refresh / re-authenticate per contract | Contract-dependent |
| Validation error | Show field-level message | No, until corrected |
| Server error | Show recoverable error | Policy-dependent |

## Integration checklist
- [ ] Contract verified against backend documentation.
- [ ] Request and response models defined.
- [ ] Nullability and optional fields handled.
- [ ] Auth and refresh behavior verified.
- [ ] Timeout and error states implemented.
- [ ] Pagination handled where applicable.
- [ ] Tests use mock or sandbox data.
- [ ] Sensitive values are redacted from logs.
