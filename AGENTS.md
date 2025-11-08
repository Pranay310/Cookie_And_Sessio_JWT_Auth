# AGENTS.md

## Build/Lint/Test Commands
- Build: `npm run build`
- Lint: `npm run lint`
- Test: `npm run test`
- Run single test: `npm test -- --testNamePattern="test name"`

## Code Style Guidelines
- Imports: Group NestJS, Express, third-party, local. Sort alphabetically.
- Formatting: 2 spaces, single quotes, semicolons, trailing commas.
- Types: Explicit TS types, generics for ExecutionContext.
- Naming: PascalCase for guards (e.g., SessionAuthGuard), camelCase vars.
- Error Handling: Return boolean in guards, handle session checks.
- Async/Await: Use in controllers, synchronous in guards.
- Comments: Explain auth logic, security measures.
- Structure: Guards for route protection, controllers for endpoints.
- Security: Check req.session.userId in guards, prevent unauthorized access.
- Testing: Test guards with mock sessions, e2e for protected routes.