# Hono

`CODE_STYLE.md` applies. This profile adds the API shape and the Hono idiom.

## Shape

- One folder per vocabulary (`groups/`, `expenses/`, …), each with four layers:
  `domain/`, `application/`, `infrastructure/`, `presentation/`.
- `domain/`: entities, value objects, pure rules, persistence ports. Depends on
  nothing.
- `application/`: use cases, DTOs, mappers. Depends on the domain.
- `infrastructure/`: Prisma or auth adapters, persistence mappers. Depends on the
  domain and the application.
- `presentation/`: Hono routes. Depends inward.
- `shared/` for what crosses vocabularies.
- `createApp.ts` composes the single Hono app; its type `AppType` is the product
  contract. The web imports it type-only and calls the API through `hc<AppType>`.
- Every folder that exports symbols has an `index.ts` barrel; imports cross folders
  through the barrel, never a member file.

## Idiom

- Use cases are `export const createX = (deps) => async (input) => { … }`; never an
  object with `execute()`.
- Dependency injection is by closures, not a container.
- Input validation uses `zValidator`; the schema is the source of the input type.
- Errors are thrown as typed domain errors and mapped by one error filter.
- The class exception in `CODE_STYLE.md` does not apply here.

## Tests

- Domain: pure functions.
- HTTP: in-process Hono, a session cookie, the API contract.
- Web: React Testing Library against the real API in-process.
- Playwright: real browser and real API, when the project decides.
