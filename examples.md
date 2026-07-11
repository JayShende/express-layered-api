# Sample Use Cases

Copy-paste prompts for **express-layered-api**. Invoke with `@express-layered-api` or `/express-layered-api`.

## Prompt formula

```
@express-layered-api [context: app path or @folder]
[action: scaffold / add / extend]
[method + path or full CRUD]
[fields + validation rules]
[auth: public / authenticated / admin / roles]
[extra: match existing style / no DB / pagination]
```

---

## Mode 1 — New project

```
@express-layered-api scaffold a new backend in ./backend
```

**Result:** full folder structure, Prisma, auth stubs, test route, dev scripts.

---

## Mode 0 — Existing app

### One-time setup (missing folders)

```
@express-layered-api I have an existing Express app in ./my-api.
Read the project first. Add missing layered folders/files
(api-error, reponses, validate, auth stubs, routes/index.ts)
without breaking existing code. Then add GET /api/v1/health.
```

### Add API to existing structured app

```
@express-layered-api I have an existing Node app in ./backend.
Read the project structure first, match existing conventions.
Then add GET /api/v1/orders with pagination. Admin only.
```

---

## Mode 2 — Single endpoints

### Public GET

```
@express-layered-api add GET /api/v1/status
that returns { status: "ok", uptime: number }. Public, no auth.
```

### Authenticated POST

```
@express-layered-api add POST /api/v1/feedback
Body: name (required), email (required), message (required).
Any authenticated user. Save to database.
```

### Admin-only GET with pagination

```
@express-layered-api add GET /api/v1/users with pagination
(page, limit) and optional search by username. Admin only.
```

### No database

```
@express-layered-api add GET /api/v1/utils/convert-currency
Query: amount, from, to. Public. No Prisma changes.
```

---

## Mode 2 — Full CRUD

```
@express-layered-api add full CRUD for products in ./backend.
Fields: name (required), price (required), description (optional).
Admin can create/update/delete. Any authenticated user can list/read.
```

**Result:**
- `POST /api/v1/products`
- `GET /api/v1/products`
- `GET /api/v1/products/:id`
- `PATCH /api/v1/products/:id`
- `DELETE /api/v1/products/:id`

---

## Mode 2 — Auth patterns

### Admin-only resource

```
@express-layered-api add CRUD for departments.
Fields: name, code. Admin only for all operations.
```

### Read public, write protected

```
@express-layered-api add CRUD for announcements.
Fields: title, body, publishedAt.
GET list and GET by id — public.
POST, PATCH, DELETE — admin only.
```

---

## Mode 2 — Extend existing domain

```
@express-layered-api add PATCH /api/v1/products/:id/archive
to the existing products API. Admin only. Sets isArchived = true.
Read existing product files first and extend them.
```

---

## Mode 2 — Action / sub-resource endpoints

```
@express-layered-api add POST /api/v1/orders/:id/cancel
Admin only. Requires reason in body. Order must exist.
```

```
@express-layered-api add POST /api/v1/requests/:id/approve
Admin only. Request must be PENDING.
```

---

## Mode 2 — Static path before :id

```
@express-layered-api add GET /api/v1/customers/suggest?q=...
Authenticated users. Returns matching customer names.
Register static /suggest before /:id.
```

---

## Mode 2 — Match an existing production codebase

```
@express-layered-api @Backend add GET /api/v1/sessions
that lists active sessions. Super admin only.
Read vip.route.ts and user.route.ts and match that style exactly.
```

---

## Mode 2 — Multiple endpoints in one prompt

```
@express-layered-api in ./backend add:
1. GET /api/v1/dashboard/summary — today's counts
2. GET /api/v1/dashboard/breakdown — by category
Both authenticated. Read existing dashboard files if present.
```

---

## After installing from skills.sh

```bash
npx skills add JayShende/express-layered-api -g -a cursor -y
```

Then in any project:

```
@express-layered-api add CRUD for inventory items.
Fields: sku, name, quantity. Admin write, user read-only.
```

---

## What the agent creates per request

| You ask for | Agent creates/updates |
|---|---|
| New resource | validator, service, controller, route, routes/index.ts, maybe Prisma |
| One more endpoint | extends same 4 domain files |
| New project | full scaffold (Mode 1) |
| Existing messy app | infra files first (Mode 0), then APIs (Mode 2) |
