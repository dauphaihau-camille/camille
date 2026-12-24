# Camille

A note-taking web application where you can think, write, and plan.

![Camille app workspace](./assets/screenshots/app-workspace-813b3e3a817f.png)

## Demo

| Resource | URL | Local |
| --- | --- | --- |
| App | https://app.camille.hau.sarl | http://localhost:5102 |
| Marketing | https://camille.hau.sarl | http://localhost:5101 |
| API Docs | https://api.camille.hau.sarl | http://localhost:5100/docs |
| Camille diagrams | https://dauphaihau-camille.github.io/camille/ | — |
| Database ERD | https://dauphaihau-camille.github.io/api/ | — |

- [Demo guide](./docs/operations/demo-guide.md) — demo accounts, seed modes, smoke checks, and safe test flows.
- [App screenshots](./docs/screenshots/app.md)
- [Marketing screenshots](./docs/screenshots/marketing.md)

## Product Capabilities

- **Realtime collaboration** — multiple users can edit the same document with shared document state and live presence foundations
- **Block-based documents** — documents are stored as structured editor blocks instead of raw HTML
- **Nested documents** — documents can contain subdocuments, allowing doc-within-doc organization
- **Offline-first editing foundation** — local editor state can survive reloads and temporary disconnection
- **Sync queue and stale-write protection** — saves are ordered so older responses cannot overwrite newer edits
- **Workspace document tree** — documents are organized by workspace, teamspace, parent-child hierarchy, favorites, and trash
- **Public document sharing** — selected documents can be published through share routes
- **Workspace access control** — document visibility and editing are controlled by workspace, teamspace, inherited grants, and roles
- **Full-text document search** — users can search workspace documents by title and body content
- **Optimistic document actions** — common actions update immediately in the UI and roll back if the request fails
- **Resumable workspace navigation** — the app remembers the user’s last active workspace and expanded document tree state
- **Multiple sign-in flows** — users can sign up or log in with email codes, Google OAuth, GitHub OAuth, or Passkey
- **Workspace AI assistant** — users can chat with Camille AI in a workspace, attach current documents as explicit context, stream structured responses, and append completed AI responses to editable documents
- **Subscription plans and entitlement gates** — workspace plans control block limits, seat-based billing, checkout/cancellation flows, and AI response access through trial and upgrade gates

## Setup

```bash
git clone --branch production git@github.com:dauphaihau-camille/camille.git
cd camille
./scripts/clone-apps
```

`./scripts/clone-apps` clones `apps/api` and `apps/web` as independent Git checkouts on their default branches.

- [Local setup](./docs/operations/local-setup.md) — install dependencies, seed demo data, and run the API, worker, app, and marketing site locally.

## Workspace Structure

This repository is the parent workspace for the Camille project. The application code lives in its own repositories, cloned into `apps/` as independent Git checkouts, so each app keeps its own history and remote repository.

- Parent workspace: [dauphaihau-camille/camille](https://github.com/dauphaihau-camille/camille)
- Frontend app: [apps/web](apps/web) — [dauphaihau-camille/web](https://github.com/dauphaihau-camille/web)
- Backend app: [apps/api](apps/api) — [dauphaihau-camille/api](https://github.com/dauphaihau-camille/api)

## Tech Stack

### Frontend

- **Framework** — [Next.js 16](https://nextjs.org/), [React 19](https://react.dev/)
- **Editor** — [BlockNote](https://www.blocknotejs.org/) with [ProseMirror](https://prosemirror.net/)
- **Collaboration and offline** — [Yjs](https://yjs.dev/), [y-indexeddb](https://github.com/yjs/y-indexeddb), [Socket.IO Client](https://socket.io/), [Dexie](https://dexie.org/)
- **UI and styling** — [Tailwind CSS](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/), [Base UI](https://base-ui.com/), [Lucide](https://lucide.dev/)
- **Data fetching and forms** — [TanStack Query](https://tanstack.com/query/latest), [ky](https://github.com/sindresorhus/ky), [React Hook Form](https://react-hook-form.com/), [Zod](https://zod.dev/)
- **Client state** — [Zustand](https://zustand-demo.pmnd.rs/)
- **Testing** — [Vitest](https://vitest.dev/), [Testing Library](https://testing-library.com/), [jsdom](https://github.com/jsdom/jsdom), [MSW](https://mswjs.io/), [Playwright](https://playwright.dev/)
- **Linting** — [Oxlint](https://oxc.rs/) with `@stylistic` and `check-file` JS plugins
- **Type checking** — `tsc --noEmit` per Next.js app and workspace package, run in one Turborepo task
- **Language** — [TypeScript](https://www.typescriptlang.org/)

### Backend

- **Framework and runtime** — [NestJS 11](https://nestjs.com/), Node.js 22, [Express 5](https://expressjs.com/)
- **Database and ORM** — [PostgreSQL](https://www.postgresql.org/), [MikroORM](https://mikro-orm.io/)
- **Cache, queues, and realtime** — [Redis](https://redis.io/), [BullMQ](https://bullmq.io/), [Socket.IO](https://socket.io/), [Yjs](https://yjs.dev/)
- **Auth** — [JWT](https://jwt.io/), [Passport](https://www.passportjs.org/) with Google and GitHub OAuth 2.0, [bcrypt](https://www.npmjs.com/package/bcrypt), [WebAuthn](https://webauthn.guide/)
- **Validation** — [Zod](https://zod.dev/), [class-validator](https://github.com/typestack/class-validator), [class-transformer](https://github.com/typestack/class-transformer)
- **AI providers** — [OpenAI](https://openai.com/), [OpenRouter](https://openrouter.ai/), [Groq](https://groq.com/), [Google GenAI](https://ai.google.dev/)
- **Storage and billing** — [AWS S3](https://aws.amazon.com/s3/), [Stripe](https://stripe.com/)
- **Observability** — [OpenTelemetry](https://opentelemetry.io/), [Pino](https://getpino.io/), [prom-client](https://github.com/siimon/prom-client)
- **Testing** — [Jest](https://jestjs.io/), [Supertest](https://github.com/ladjs/supertest), [Hurl](https://hurl.dev/)
- **Linting** — [Oxlint](https://oxc.rs/) with type-aware rules and `@stylistic`/`check-file` JS plugins
- **Type checking** — [tsrs](https://github.com/oxc-project/tsrs) 7.1 (Rust port of the TypeScript 7.1 compiler)
- **Language** — [TypeScript](https://www.typescriptlang.org/)

### Tooling

- **Workspace and monorepo** — [Bun](https://bun.sh/), [pnpm](https://pnpm.io/), [Turborepo](https://turborepo.com/)
- **API contract** — OpenAPI spec published as `@dauphaihau-camille/api-spec`, consumed with [openapi-typescript](https://openapi-ts.dev/)
- **Quality** — [Oxlint](https://oxc.rs/) (type-aware API, with `@stylistic` and `check-file` JS plugins), [tsrs](https://github.com/oxc-project/tsrs), Husky, lint-staged

## Verification

```bash
./scripts/verify          # all: api, spec, api-types, web
./scripts/verify api
./scripts/verify spec
./scripts/verify api-types
./scripts/verify contract
./scripts/verify web
./scripts/verify app
./scripts/verify marketing
./scripts/verify shared
./scripts/verify e2e
```

- `api` runs API lint, typecheck, and unit tests; `web` runs the web monorepo checks.
- `spec` verifies the committed OpenAPI document and the `api-spec` package copy; `api-types` verifies the generated web types.
- `contract` checks the OpenAPI document against the last published `@dauphaihau-camille/api-spec` for breaking changes and enforces the semver bump. It needs GitHub Packages read access: set `NODE_AUTH_TOKEN` (a token with `read:packages` for `dauphaihau-camille`) and a `~/.npmrc` entry such as `//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}`, or point `NPM_CONFIG_USERCONFIG` at a file that contains it. Without credentials the command fails closed with a 401 instead of guessing.
- `apps/api/api/openapi.json` is the committed contract. `apps/web/packages/shared/src/api/generated/openapi.d.ts` is generated from it; do not edit the generated types by hand.

## Documentation

- [Frontend patterns and capabilities](./apps/web/README.md#implemented-patterns-and-capabilities)
- [Backend patterns and capabilities](./apps/api/README.md#implemented-patterns-and-capabilities)

## Contact

For any inquiries or feedback, feel free to contact [me](mailto:dauphaihau@gmail.com).
