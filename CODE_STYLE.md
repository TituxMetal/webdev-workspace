# Code style

The code-level invariants for every project. Stack-specific idiom lives in
`STACKS/<technology>.md`. A project may override a rule in its
`CODING_STANDARDS.md`, and says why.

Architecture is not here. A project's shape lives in its `docs/architecture.md`;
the selected stack profiles define the idiom.

## Exports

- Named exports only.
- `export default` only where a tool requires it, and only in root config files
  (`vite.config.ts`, `playwright.config.ts`, `drizzle.config.ts`, `astro.config.mjs`).
  Never in `src/`.
- A folder or feature may expose one public entry point; the stack profile or the
  project's `docs/architecture.md` defines the shape.

## Functions and classes

- Use `const` arrow functions. No `function` keyword.
- Classes only where the framework requires them; the selected stack profile names
  the exception. Everywhere else, use a function or a plain object.
- No `this` outside a framework-required class.

## Types

- `type` over `interface`, except when augmenting a module.
- No `enum`; use a union of literals.
- No `any`. `as` only at a boundary where the runtime shape is genuinely unknown,
  with a comment saying why.
- Exported functions declare their return type. Local callbacks may infer.
- No non-null assertion `!` unless the invariant is obvious and commented.

## Naming

- Folders kebab-case.
- React component files PascalCase; exported component names PascalCase.
- Module files camelCase, plus a role suffix when the role exists
  (`*.client.ts`, `*.schema.ts`, `*.store.ts`, `*.types.ts`, `*.uc.ts`, `*.vo.ts`).
- Exported types PascalCase; no `I` prefix.
- A function file is never PascalCase.
- Domain vocabulary comes from `GLOSSARY.md`. If a term is missing, propose it; do
  not invent a synonym.

## Files

- One concept per file. No file with several exported components.
- No dead code, no commented-out code, no banner comments.
- A file that grows past the project's limit is split; the audit records the limit.
- Comments explain why, not what. English. JSDoc only on a public contract.

## Tests

- Unit and integration tests are `.spec`, colocated, same base name as the source.
  `amount.vo.ts` → `amount.vo.spec.ts`. Never `.test`.
- One file, one spec. Exempt: barrels, entries, configs, pure type modules.
- New specs use `describe` / `it`. Playwright is the technical exception: it exports
  `test` / `test.describe`, so its specs use those.
- Playwright lives in `e2e/`, a separate runner, only when the project decides.
- Arrange / Act / Assert, separated by a blank line. No `// Arrange`.
- Test behaviour at a public seam, not implementation details.
- Test titles are English.

## Errors and async

- Throw typed errors, never strings.
- No empty catch. If a failure is expected, handle it explicitly.
- `async`/`await`, no `.then()` chains.

## Formatting

- The formatter owns quotes, semicolons, indentation and line width. Do not
  hand-restyle; run the project's format command.
- Imports carry no file extension.

## Language

The workspace rule is in `AGENTS.md`. Code, comments and test titles are English;
visible UI strings may be French. One language per document.
