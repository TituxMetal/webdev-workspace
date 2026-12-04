# React

`CODE_STYLE.md` applies. This profile adds the frontend shape and the React idiom.

## Shape

- `features/<name>/` with a public `index.ts`. Internal folders as needed:
  `components/`, `hooks/`, `lib/`, `api/`, `schemas/`, `store/`, `types/`,
  `utils/`. Never an empty folder.
- `pages/` when the project has route files. A single-page app may use `App.tsx`
  plus a routing module instead.
- `components/ui/` for shared primitives; `components/icons/` for the icon set;
  `lib/` for shared seams (HTTP client, formatting, router).
- **No `domain/`, `application/` or `infrastructure/` in a pure React app.** If the
  project has a server-side model, it lives in the API app; this profile does not
  invent layers for it.
- Cross-feature imports go through the feature's public entry point, never its
  internal files.

## Idiom

- Components are `export const Name = (props) => …`.
- Hooks are `useName`; a hook that returns state and actions lives in the feature.
- State: local first. A small store (nanostores by default) when state crosses
  components. No global store without a reason.
- Forms: react-hook-form + zod when the project has forms. The schema lives beside
  the feature; the form container owns validation and API errors; the fields are
  pure presentation.
- Routing is the project's choice (Hono client router, React Router, Astro pages).
  It is recorded in `docs/architecture.md`.
- Data fetching goes through the feature's API client, not directly from components.

## Tests

- React Testing Library against the real API when the project has one. A fake
  client is a project decision, not a default.
- Playwright only when the project decides.
- No unit tests for pure presentational components; test behaviour at the feature
  seam.
