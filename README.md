# Customer Feedback Analyzer POC

Multi-modal customer feedback analysis pipeline using AWS AI/ML services and Amazon Bedrock.

## Architecture

**4-Step Pipeline:**
1. **Data Validation** — Glue Data Quality + Lambda validators + CloudWatch metrics
2. **Multimodal Processing** — Comprehend (text), Textract (images), Transcribe (audio), Lambda (surveys)
3. **FM Data Formatting** — Bedrock/Claude prompt templates and invocation
4. **Quality Enhancement** — Entity extraction, normalization, feedback loop

**Frontend:** React + TypeScript + Cloudscape Design System on S3/CloudFront

## Prerequisites

- Node.js 20+
- AWS CLI configured with appropriate credentials
- AWS CDK CLI (`npm install -g aws-cdk`)
- Bedrock model access enabled for `anthropic.claude-3-sonnet-20240229-v1:0`

## Setup

```bash
npm install
cd infrastructure && npm install && cd ..
cd backend && npm install && cd ..
cd frontend && npm install && cd ..
```

## Deploy

```bash
# Deploy all stacks
./scripts/deploy.sh

# Or manually
cd infrastructure && npx cdk deploy --all
```

## Create a User

```bash
export USER_POOL_ID=<from stack output>
export TEST_EMAIL=<email>
export TEST_PASSWORD=<temp-password>
./scripts/create-user.sh
```

## Seed Sample Data

```bash
export RAW_BUCKET=<from stack output>
npm run seed
```

## Run Tests

```bash
npm test
```

## Project Structure

See [.kiro/steering/structure.md](.kiro/steering/structure.md) for full layout.

## Tech Stack

See [.kiro/steering/tech.md](.kiro/steering/tech.md) for full details.
