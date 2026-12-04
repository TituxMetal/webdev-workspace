# NestJS

`CODE_STYLE.md` applies, with one exception: Nest requires classes and decorators.
This profile adds the backend shape and the Nest idiom.

## Shape

- One module per vocabulary (`users/`, `warehouse/`, …), each with three layers:
  `domain/`, `application/`, `infrastructure/`.
- `domain/`: `entities/`, `value-objects/`, `repositories/` (ports), `exceptions/`,
  pure rules.
- `application/`: `use-cases/`, `dtos/`, `mappers/`, `services/`.
- `infrastructure/`: `controllers/`, `repositories/` (database adapters),
  `mappers/`.
- A Nest module file (`*.module.ts`) wires the providers. `main.ts` and
  `app.module.ts` are the entry and the composition root.
- Controllers receive HTTP and delegate to use cases; they do not hold business
  logic.

## Idiom

- Classes with decorators (`@Injectable`, `@Controller`, `@Module`).
- Constructor injection; no service locator.
- DTOs use `class-validator` / `class-transformer`; the validation pipe is the
  boundary.
- Domain exceptions map to HTTP in one filter.

## Tests

- Domain and use cases: unit tests with the project's runner (Bun test or Jest).
- HTTP: end-to-end with `supertest` against the Nest app.
- The frontend is covered by its own profile (Astro or React).
