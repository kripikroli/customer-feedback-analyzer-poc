# API Standards

## REST Conventions
- Base path: `/feedback`
- Endpoints: `POST /feedback/upload`, `POST /feedback/analyze`, `GET /feedback/results`, `GET /feedback/results/{id}`, `GET /feedback/metrics`
- All endpoints require Cognito JWT in `Authorization` header

## Response Format
```json
{
  "success": true,
  "data": {},
  "error": null
}
```

## Error Format
```json
{
  "success": false,
  "data": null,
  "error": { "code": "VALIDATION_ERROR", "message": "Description" }
}
```

## HTTP Status Codes
- 200: Success
- 400: Bad request / validation error
- 401: Unauthorized
- 404: Not found
- 500: Internal server error
