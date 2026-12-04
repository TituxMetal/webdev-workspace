# Astro

`CODE_STYLE.md` applies. This profile adds the Astro shape. A project picks one of
two variants and records it in `docs/architecture.md`.

## Content site

- `src/content/docs/` (or the project's collection), `src/pages/`, `src/layouts/`,
  `src/styles/`.
- Starlight when the site is a documentation book; the sidebar is explicit.
- Static build; no client JavaScript unless an island genuinely needs it.
- Link validation is part of the build (`starlight-links-validator` or the
  project's equivalent).

## App shell

- `src/pages/` for routes, `src/layouts/` for shells, `src/features/` for React
  features, `src/components/ui/` for shared primitives, `src/lib/` for shared
  seams.
- The API is a separate app; Astro does not hold business logic. An SSR adapter is
  for the shell or the API client, not for domain rules.
- React islands carry `client:*` directives only where interactivity is needed;
  keep the client bundle small.

## Idiom

- `.astro` files for pages and layouts; React for interactive islands.
- Props are typed.
- For the React parts, `STACKS/react.md` applies.

## Tests

- Content site: the build and the link validator are the contract.
- App shell: Playwright for the routes and the islands, when the project decides.
