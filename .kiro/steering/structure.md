# Project Structure

```
customer-feedback-analyzer/
├── .kiro/steering/          # Kiro steering files (product, tech, structure, standards)
├── infrastructure/          # CDK stacks
│   ├── bin/app.ts           # CDK app entry point
│   ├── lib/*.ts             # One stack per domain
│   └── test/*.test.ts       # CDK assertion tests
├── backend/
│   ├── lambdas/             # Lambda handlers grouped by pipeline stage
│   │   ├── validation/
│   │   ├── processing/
│   │   ├── formatting/
│   │   ├── enhancement/
│   │   └── api/
│   └── shared/              # Shared logger, types, constants, prompt templates
├── frontend/src/
│   ├── components/          # React components (Login, Upload, Results, Metrics)
│   └── services/            # API client, auth helpers
├── sample-data/             # Sample inputs + seed script
└── scripts/                 # deploy.sh, create-user.sh
```

## Naming Conventions
- CDK stacks: `PascalCase` (e.g., `StorageStack`)
- Lambda files: `kebab-case.ts` (e.g., `validate-text-review.ts`)
- React components: `PascalCase.tsx` (e.g., `Upload.tsx`)
- Test files: colocated as `<name>.test.ts` or `<name>.test.tsx`
- Shared types: interfaces prefixed with `I` only when needed for disambiguation

## Import Patterns
- Relative imports within a package (`./`, `../`)
- Shared backend code imported from `../shared/`
- No circular dependencies between packages
