# Security Policies

## Secrets
- Never hardcode API keys, passwords, or secrets in code
- Use environment variables for runtime configuration
- Cognito App Client: no client secret (public client for SPA)

## IAM
- Least privilege: each Lambda gets only the permissions it needs
- No wildcard (`*`) resource ARNs — scope to specific buckets, tables, models

## PII
- Log structured metadata, never log raw customer feedback content
- Redact PII in examples and documentation

## Authentication
- All API endpoints protected by Cognito JWT authorizer
- No self-signup — admin-created users only
- Temporary password required on first login

## Data
- S3 buckets encrypted with SSE-S3
- DynamoDB encryption at rest enabled (default)
- CORS restricted to CloudFront domain
