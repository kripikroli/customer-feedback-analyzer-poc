# Testing Standards

## Framework
- Jest for all TypeScript code

## Backend Lambda Tests
- Test only core business logic (validation rules, data transformations, prompt construction, threshold logic)
- Mock AWS SDK clients — never call real services in tests
- Colocate test files: `validate-text-review.test.ts` next to `validate-text-review.ts`

## CDK Stack Tests
- Use `assertions.Template.fromStack()` for key resource property checks
- No snapshot tests for CDK — assertion-based only

## React Component Tests
- Snapshot tests only via `render()` + `toMatchSnapshot()`
- Use React Testing Library
- Colocate: `Upload.test.tsx` next to `Upload.tsx`

## Service Tests (api.ts, auth.ts)
- Test business logic: token handling, error mapping, request construction
