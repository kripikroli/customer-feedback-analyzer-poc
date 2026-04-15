# Technology Stack

## Language
- TypeScript throughout (CDK, Lambda handlers, React frontend)

## Infrastructure
- AWS CDK v2 (TypeScript)
- Multi-stack architecture: Storage, Auth, Validation, Processing, Formatting, Enhancement, API, Frontend

## AWS Services
| Service | Purpose |
|---------|---------|
| S3 | Raw + processed data storage |
| DynamoDB | Analysis results |
| Lambda | All compute (Node.js 20.x runtime) |
| API Gateway | REST API with Cognito authorizer |
| Cognito | User authentication (admin-created users) |
| Glue Data Quality | Structured data validation rules |
| Comprehend | Sentiment analysis, entity extraction |
| Textract | Image text extraction |
| Transcribe | Audio transcription |
| Bedrock | Claude model for deep analysis |
| CloudFront + S3 | Frontend hosting |
| CloudWatch | Logging, metrics, monitoring |

## Bedrock Model
- Model ID: `anthropic.claude-3-sonnet-20240229-v1:0`
- Used for: sentiment insights, theme extraction, summarization, multimodal analysis

## Libraries
- `@aws-lambda-powertools/logger` — structured Lambda logging
- `@aws-sdk/client-*` — AWS SDK v3 clients
- React 18 + Vite — frontend
- `@cloudscape-design/components` — UI component library
- Jest — testing framework
- React Testing Library — component snapshot tests

## Coding Conventions
- Prefer `const` over `let`; never use `var`
- Use async/await, never raw Promises
- All Lambda handlers export a named `handler` function
- Use barrel exports (`index.ts`) in shared modules
- Error handling: always catch and log with structured logger before re-throwing
