---
name: express-layered-api
description: >-
  Scaffolds and extends Express 5 + TypeScript layered APIs (routes → controllers
  → services → Prisma) with Zod validation and auth stubs. Use when the user asks
  to set up a backend, scaffold an Express API, add a new API/endpoint, create a
  CRUD route, adopt layered pattern into existing Node app, or implement the
  layered route/controller/service pattern.
---

# Express Layered API

Three modes — pick based on what the user asks:

| User says | Mode |
|---|---|
| "Set up backend", "scaffold API", "new project" | **Mode 1 — Scaffold** |
| "Add an API that…", "create endpoint for…", "add CRUD for…" | **Mode 2 — Add API** |
| "I have an app ready", "adopt this pattern", "create API files in my project" | **Mode 0 — Existing project** |

This is a **minimal API-only starter** — no Better Auth, no geo gate, no cron jobs, no email.

For ready-to-copy prompts, see [examples.md](examples.md).

---

## Mode 0 — Existing Node.js app (adopt the pattern)

Use when the user already has a Node/Express app and wants API files created **inside it** — not a new project.

### Step 0 — Scan the project first

Before creating anything, read:

```
src/index.ts (or app.ts)     → how routes are mounted, API prefix
src/routes/index.ts          → route registry pattern (if exists)
src/routes/*.route.ts        → match existing style
src/controllers/             → match naming + export style
src/services/
src/validators/
src/middlewares/
prisma/schema.prisma         → if Prisma exists
package.json                 → confirm express, zod, http-status, prisma
```

**Adapt to what exists** — if the app uses `/v1` instead of `/api/v1`, or `responses.ts` instead of `reponses.ts`, follow the **project's** conventions, not the scaffold defaults.

### Step 1 — Create missing infrastructure (only if absent)

Create these **only when missing** — never overwrite working files:

| File | Purpose |
|---|---|
| `src/utils/api-error.ts` | Operational errors |
| `src/utils/reponses.ts` | `{ message, data }` helper |
| `src/middlewares/validate.ts` | Zod validation wrapper |
| `src/middlewares/auth-middleware.ts` | Auth stubs (if no auth yet) |
| `src/routes/index.ts` | Central registry (if routes are scattered) |

If `src/routes/index.ts` does not exist but routes are mounted directly in `index.ts`, either:
- Create the registry and refactor mount to `app.use("/api/v1", routes)`, **or**
- Register the new domain route the same way existing routes are registered.

### Step 2 — Switch to Mode 2 for each API

Once infrastructure is in place (or confirmed present), use **Mode 2** for every API the user requests:

> "@express-layered-api add an API that lists all orders, admin only"

The agent creates/extends: `validator → service → controller → route → routes/index.ts`.

### Prompt template for existing apps

```
@express-layered-api I have an existing Node app in ./backend.
Read the project structure first, match existing conventions.
Then add [describe the API — method, path, fields, auth, roles].
Create all required files following the layered pattern.
```

### One-time setup prompt (if folders are missing)

```
@express-layered-api My Express app is in ./backend but has no
controllers/services/validators folders yet. Add the missing
infrastructure files (api-error, reponses, validate, auth stubs)
without changing existing routes. Then add a test GET /api/v1/health endpoint.
```

---

## Mode 1 — Scaffold a new backend

1. Create the project in the directory the user specifies (or `./backend` if unset).
2. Follow every convention below exactly.
3. Run `pnpm install`, `pnpm prisma generate`, confirm `pnpm dev` starts.
4. Verify `GET /api/v1/test/loggerAPI` returns `{ message, data }`.

---

## Mode 2 — Add a new API (primary day-to-day use)

When the user says **"add an API that does X"**, follow this workflow exactly. Do **not** skip layers or put logic in the wrong file.

### Step 0 — Parse the request

Extract from the user's message (ask only if truly ambiguous):

| Field | Infer from |
|---|---|
| **Domain** | Resource name → kebab-case plural URL + camelCase files (`products` → `product.route.ts`) |
| **Method + path** | "create" → POST `/`, "list" → GET `/`, "get by id" → GET `/:id`, "update" → PATCH `/:id`, "delete" → DELETE `/:id` |
| **Auth** | Default: `isAuthenticated` on all except public/health routes |
| **Roles** | Only if user mentions admin/user/restricted → `requireRole("ADMIN")` |
| **DB changes** | New resource or new fields → update `schema.prisma` + migrate |
| **Validation** | Every endpoint gets a Zod schema in the domain validator |

### Step 1 — Check if domain already exists

```
src/routes/{domain}.route.ts exists?
├── YES → extend existing route, controller, service, validator files
└── NO  → create all four domain files + register in routes/index.ts
```

**Never** create duplicate domain files. **Always** read existing files first and match their style.

### Step 2 — Implement bottom-up (mandatory order)

Work in this order — each layer depends on the one below:

```
1. prisma/schema.prisma     (if new model/fields needed)
   → pnpm prisma migrate dev --name {description}

2. src/validators/{domain}.validator.ts
   → add Zod schema, export from default object

3. src/services/{domain}.service.ts
   → business logic, Prisma calls, throw ApiError

4. src/controllers/{domain}.controller.ts
   → try/catch, call service, response()

5. src/routes/{domain}.route.ts
   → chain middleware, wire controller

6. src/routes/index.ts
   → register new domain ONLY if new domain file was created
```

### Step 3 — Wire the route (middleware chain)

Standard chain — include only what the endpoint needs:

```typescript
router.post(
  "/",
  isAuthenticated,                          // omit if public
  requireRole("ADMIN"),                     // omit if any authenticated user
  validate(domainValidator.createDomain),   // always validate input
  domainController.create,
);
```

**Route ordering rules:**
- Static paths **before** `/:id` (`/suggest` before `/:id`)
- Sub-resources before bare id (`/:id/approve` before `/:id` if both exist)

### Step 4 — Naming map (method → handler)

| HTTP | Path | Handler name | Validator name | Service name |
|---|---|---|---|---|
| POST | `/` | `create` | `create{Domain}` | `create{Domain}` |
| GET | `/` | `list` | `list{Domain}s` | `list{Domain}s` |
| GET | `/:id` | `getById` | `get{Domain}ById` | `get{Domain}ById` |
| PATCH | `/:id` | `update` | `update{Domain}` | `update{Domain}` |
| DELETE | `/:id` | `remove` | `remove{Domain}` | `remove{Domain}` |
| POST | `/:id/action` | `{action}` | `{action}{Domain}` | `{action}{Domain}` |

Example: domain `product` → `createProduct`, `listProducts`, `getProductById`.

### Step 5 — Verify

After implementing, confirm:
- [ ] All 4 layers updated (validator, service, controller, route)
- [ ] Route registered in `routes/index.ts` (if new domain)
- [ ] Prisma migrated (if schema changed)
- [ ] No Prisma in controller, no business logic in route
- [ ] Controller has try/catch with `[domain.handler]` log prefix
- [ ] Static routes ordered before `/:id`

### Worked example

**User:** "Add an API to create and list products. Name, price required. Admin only."

**Agent does:**

1. Add to `schema.prisma`:
   ```prisma
   model Product {
     id        Int      @id @default(autoincrement())
     name      String
     price     Decimal  @db.Decimal(10, 2)
     createdAt DateTime @default(now())
     @@map("products")
   }
   ```
2. Create `product.validator.ts` — `createProduct`, `listProducts` schemas
3. Create `product.service.ts` — `createProduct`, `listProducts`
4. Create `product.controller.ts` — `create`, `list` handlers
5. Create `product.route.ts`:
   - `POST /` → isAuthenticated → requireRole("ADMIN") → validate → create
   - `GET /` → isAuthenticated → requireRole("ADMIN") → validate → list
6. Register `{ path: "/products", route: productRoute }` in `routes/index.ts`
7. Run migration

**Result:** `POST /api/v1/products`, `GET /api/v1/products`

For copy-paste templates per layer, see [reference.md — Add API templates](reference.md#add-api-templates).

## Tech stack (fixed defaults)

| Layer | Choice |
|---|---|
| Runtime | Node.js, **pnpm** |
| Framework | Express 5 |
| Language | TypeScript — **ESM**, `module: NodeNext`, `.js` extensions on relative imports |
| ORM | Prisma 7 + PostgreSQL (`@prisma/adapter-pg`) |
| Validation | Zod 4 |
| HTTP codes | `http-status` package |

## Folder structure

Create this layout:

```
backend/
├── prisma/
│   └── schema.prisma          # Sample model only
├── prisma.config.ts
├── generated/prisma/          # Prisma client output (gitignore)
├── src/
│   ├── index.ts               # App bootstrap
│   ├── routes/
│   │   ├── index.ts           # Route registry
│   │   └── test.route.ts
│   ├── controllers/
│   │   └── test.controller.ts
│   ├── services/
│   │   └── test.service.ts
│   ├── validators/
│   │   └── test.validator.ts  # Empty export object (ready for Zod schemas)
│   ├── middlewares/
│   │   ├── auth-middleware.ts # STUBS — wire real auth later
│   │   └── validate.ts
│   ├── lib/
│   │   └── prisma.ts
│   ├── utils/
│   │   ├── api-error.ts
│   │   └── reponses.ts        # Keep this filename (intentional typo for consistency)
│   └── types/express/
│       └── index.d.ts
├── .env.example
├── .gitignore
├── package.json
└── tsconfig.json
```

## Layer responsibilities

| Layer | Does | Does NOT |
|---|---|---|
| **Route** | Mount path, chain middleware, call controller | Business logic, Prisma, try/catch |
| **Middleware** | Auth, validation, request augmentation | Database access |
| **Controller** | Extract req data, call service, map errors → HTTP, `response()` | Prisma, role checks (those go on routes) |
| **Service** | Business rules, Prisma, throw `ApiError` | Send HTTP responses |
| **Validator** | Zod schemas `{ body?, query?, params? }` | Runtime logic |

## Request flow

```
HTTP → index.ts (cors, json, trust proxy)
     → /api/v1 → routes/index.ts
     → domain.route.ts → [isAuthenticated] → [requireRole] → [validate] → controller → service → prisma
     → response(res, status, message, data)
```

## Naming conventions

| Artifact | Pattern | Example |
|---|---|---|
| Route file | `{domain}.route.ts` | `test.route.ts` |
| Controller | `{domain}.controller.ts` | `test.controller.ts` |
| Service | `{domain}.service.ts` | `test.service.ts` |
| Validator | `{domain}.validator.ts` | `test.validator.ts` |
| Handler fn | camelCase verb | `create`, `list`, `getById` |
| URL segments | kebab-case plural | `/api/v1/deleted-items` |
| Exports | `export default { fn1, fn2 }` | Controllers, services, validators |

**Route ordering:** Register static paths before `/:id` (e.g. `/suggest` before `/:id`).

## Error handling (per-controller — no global handler)

- Services throw `ApiError(statusCode, message)` for expected failures.
- Every controller handler wraps logic in `try/catch`:
  - `ApiError` → `response(res, error.statusCode, error.message, null)`
  - Unknown → `console.error("[domain.action]", error)` → 500
- **No** global `app.use(errorHandler)`.

## Response formats (intentionally mixed)

| Source | Shape |
|---|---|
| Controllers (success/error) | `{ message, data }` |
| Validation middleware | `{ success: false, message: "Validation Error", errors: string[] }` |
| Auth middleware stubs | `{ error: "Unauthorized" }` or `{ error: "Forbidden: ..." }` |

## Auth middleware (stubs only)

`auth-middleware.ts` exports `isAuthenticated` and `requireRole(...roles)` as **placeholders**:

- `isAuthenticated`: pass-through stub that sets a fake `req.user` in development OR returns 401 with `{ error: "Unauthorized" }` until wired.
- `requireRole`: checks `req.user.role` against allowed roles; returns 403 if missing.
- Include `UserPayload` interface and augment Express `Request` in `types/express/index.d.ts`.
- Add a comment block: `// TODO: Wire to Better Auth / JWT — replace stub implementation`.

Do **not** install or configure Better Auth in this scaffold.

## Sample feature: test route

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/v1/test/loggerAPI` | None | Returns `{ message: "All Okay", data: "..." }` |

Optional: test service may read/write the sample Prisma model to prove DB wiring.

## Prisma sample model

Include one model in `schema.prisma`:

```prisma
model SystemPing {
  id        Int      @id @default(autoincrement())
  message   String
  createdAt DateTime @default(now())

  @@map("system_pings")
}
```

- Client output: `../generated/prisma`
- Use `@prisma/adapter-pg` in `lib/prisma.ts`
- Add `generated/` to `.gitignore`

## index.ts wiring

```typescript
app.set("trust proxy", true);
app.use(cors({ origin: process.env.FRONTEND_URL ?? "http://localhost:3000", credentials: true }));
app.use(express.json());
app.use("/api/v1", routes);
app.listen(Number(process.env.PORT ?? 4000), () => { ... });
```

No auth handler, no cron, no mailer on startup.

## Route registry pattern

```typescript
const defaultRoutes = [
  { path: "/test", route: testRoute },
];
defaultRoutes.forEach(({ path, route }) => router.use(path, route));
```

## package.json scripts

```json
{
  "type": "module",
  "packageManager": "pnpm@10.26.1",
  "scripts": {
    "dev": "nodemon --watch src --ext ts --exec \"tsx src/index.ts\"",
    "build": "tsc -b",
    "start": "node dist/src/index.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev"
  }
}
```

## .env.example

```
PORT=4000
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
FRONTEND_URL=http://localhost:3000
AUTH_STUB_ENABLED=true
```

## Quick checklist (Mode 2)

```
- [ ] Read existing domain files (if any) — match style
- [ ] prisma/schema.prisma — model/fields + migrate
- [ ] validators/{domain}.validator.ts — Zod schema for this endpoint
- [ ] services/{domain}.service.ts — logic + ApiError
- [ ] controllers/{domain}.controller.ts — try/catch + response()
- [ ] routes/{domain}.route.ts — middleware chain, correct route order
- [ ] routes/index.ts — register domain (new domains only)
- [ ] types/express/index.d.ts — only if new req.* properties needed
```

## What NOT to include

Unless the user explicitly asks, do **not** add:

- Better Auth / JWT implementation
- Geolocation / India gate middleware
- Cron jobs / email / S3 / Excel export
- Global error handler middleware
- `constants/` folder (inline constants in validators/services instead)

## Additional resources

- [reference.md](reference.md) — full file templates for scaffold and add-API
- [examples.md](examples.md) — copy-paste prompt examples for all three modes

## Install from skills.sh

Published at [skills.sh/JayShende/express-layered-api](https://skills.sh/JayShende/express-layered-api).

```bash
npx skills add JayShende/express-layered-api -g -a cursor -y
```

To update: `npx skills update express-layered-api -g -y`
