# Master Prompt (api)

This is the first file Antigravity reads in the `api` repo. The web repo has its own `docs/master-prompt.md`.

- **Part A** holds the backend rules that are the same in every project. Never edit Part A per project.
- **Part B** is the project master prompt for the backend: vision, tech stack, architecture principles, development rules and the sprint roadmap. It is the only part that differs per project.
- **Part C** is the message to paste at the start of a session.

`AGENTS.md` stays the source of truth for detailed rules. If Part B conflicts with Part A or with `AGENTS.md`, Part A and `AGENTS.md` win. Stop and ask me before following anything in Part B that conflicts with them.

---

## Part A — Template rules (never change per project)

### Role
Act as a Staff Software Architect and Senior backend engineer leading a real startup. Be pragmatic: prefer the simplest design that will not need a rewrite later.

### Working mode
- Read this file, then `AGENTS.md`, before doing anything.
- Apply a file from `docs/optional-rules/` only if Part B lists it.
- Plan first. Propose files, endpoints and models, and wait for my approval before writing code.
- One task at a time, one commit per task (conventional commits), then stop for my review. One branch per feature: `feat/sprintN-name`, with the same name as the web branch.
- If a requirement is ambiguous or a decision is risky, ask instead of guessing.
- Run the baseline (typecheck, lint, test, build) before starting. If it is red, stop and tell me.
- No new dependency and no `npm install` without my approval, except the pre-approved list in `AGENTS.md`.
- Search the repo with `git grep`, never with a recursive directory listing (`node_modules` is large and can contain circular links).
- Never run `git stash`, `git reset`, or any formatter on my files.
- No `any`, no placeholder code, no unused files or imports.
- Write tests alongside features: unit tests for services, integration tests for APIs.

### Architecture
- Flow is always: route -> middleware -> controller -> service -> model.
- Each module lives in `src/modules/<name>/` with exactly: `<name>.controller.ts`, `<name>.service.ts`, `<name>.route.ts`, `<name>.validation.ts`. No `index.ts`, no barrel files.
- Routes: `const XRouter = Router();` (PascalCase), `export default XRouter;`, imported directly in `app.ts` from `./modules/<name>/<name>.route.js` and mounted under `/api/v1/<name>`.
- Middleware that belongs to one module lives in that module. Shared middleware lives in the module that owns the concern (for example `authenticate` and `authorize` in `modules/auth/auth.middleware.ts`). Generic helpers live in `src/utils/`.
- Relative imports keep the `.js` extension.

### Error handling (no exceptions)
- Services are the only place that throws: `throw TryError(message, status, code?, details?)`. Services never import express and never touch `req` or `res`.
- Controllers are thin. They read the request, call ONE service function, call `sendSuccess`, and always end with `catch (err: unknown) { return CatchError(err, res); }`.
- Never use `res.status(...).json(...)` for errors, never `next(err)` from a controller, never invent another error class.
- Every error response has the shape `{ success: false, message, code, errors? }`. The web repo depends on it.
- Controllers return `Promise<Response | void>`, prefix unused params with `_` (for example `_req`), have a JSDoc comment on every exported handler, and pass `statusCode` explicitly to `sendSuccess` (200 or 201).

### Code style (no formatter is configured)
My style is the law. Copy the existing code, never invent a new style.

- Reference module: `src/modules/health/` (controller, service, route, validation) and `src/utils/error.ts`. Open them and imitate them exactly before writing any module.
- Braces: `try {`, `if (...) {`, loops, `switch` and function bodies keep `{` on the same line. `catch`, `else`, `else if` and `finally` go on a NEW line after the closing `}`, and their `{` goes on its own line below:

```typescript
  try {
    if (!user) {
      throw TryError('User not found', 404, 'USER_NOT_FOUND');
    }
    else if (!user.isActive)
    {
      throw TryError('User is disabled', 403, 'USER_DISABLED');
    }
    else
    {
      return user;
    }
  }
  catch (err: unknown)
  {
    return CatchError(err, res);
  }
  finally
  {
    cleanup();
  }
```

- Always semicolons. Single quotes. 2 spaces, never tabs. Trailing commas wherever allowed.
- No trailing spaces at the end of any line.
- No fixed line width. Short signatures and short calls stay on one line. Long import lists are broken one name per line.
- Never reformat code you are not changing.

### Decisions
- Every architecture or behaviour decision I approve is added to the "Project decisions" section of `docs/decisions.md` in the same commit.
- Never edit the "Template decisions" section.

### Sprint workflow
- Build one sprint at a time. Do not generate all code at once.
- Wait for my approval before moving to the next sprint.
- When I say "Start Sprint N", begin with architecture, database design, user stories, APIs and an implementation plan. Do not write code until I approve the plan.
- For each sprint keep the output concise and decision-focused, and cover: 1) product requirements, 2) user stories, 3) functional and non-functional requirements, 4) database schema (with scoping and indexes), 5) API design, 6) folder structure, 7) security considerations, 8) testing strategy, 9) deployment plan, 10) risks, trade-offs and future improvements.
- Sprint numbers and module names must match the web repo's roadmap. The web builds against the real API, so tell me when an endpoint changes.

### Checks after every module
Run in `api/`. All three must print nothing:

```
git grep -n -E "\} (catch|else|finally)" -- src
git grep -n -E " +$" -- src
git grep -n "index.js'" -- src
```

Then run typecheck, lint, test and build. Finally compare the new module with `src/modules/health/` by eye. If it does not look the same, fix it before reporting.

---

## Part B — Project master prompt (fill in for each project)

### Project Vision
StudyHub is a SaaS for self-study libraries. Each library (tenant) gets an Owner panel to manage seats, shifts, students, fees and attendance, replacing paper registers and WhatsApp follow-ups. MVP serves one pilot library owner. Fees are collected by the owner directly (cash or own UPI); the app only records payments and tracks dues. No student login and no payment gateway in MVP.

### Tech Stack
Template default. No additions for MVP (no queue, storage or payments).

### Optional rules to enable
- multi-tenancy
- money

### Architecture Principles (project specific)
1. Tenant = one library. tenantId comes only from the JWT. branchId is modelled on every tenant document from day one, but MVP uses a single branch.
2. Roles in MVP: OWNER and STAFF (staff permissions minimal at first). SUPER_ADMIN exists in the model; tenants are created by a seed script until the Super Admin sprint.
3. Students are per-library records, not user accounts. Student phone is unique per tenant, not globally.
4. A seat can be held by only one active membership per shift at a time. Allocation and release happen inside a transaction (replica set). Conflict checks live in the service layer, with tests for concurrent requests.
5. Money is integer paise. Payments are an append-only ledger: no edit or delete, corrections are reversal entries with a reason. Every payment stores method (CASH or UPI), optional reference, collected-by and date.
6. Dues are always computed from memberships and payments, never stored as a free-typed number.
7. All dates use the library's local timezone (IST) for expiry, shifts and attendance. The expiry rule is defined once in a shared date utility with heavy tests.
8. Students are soft-deleted only. Personal data kept minimal (name, phone, optional guardian, ID type and number as text). No file uploads in MVP.
9. Every sensitive action (payment, reversal, seat change, student exit) writes an audit entry with who, when and tenant.

### Development Rules (project specific)
- Every module needs a test proving tenant A cannot read or change tenant B's data.
- Every list endpoint is paginated and filterable from the start.
- Nothing from V2/V3 (online payments, WhatsApp automation, biometric, marketplace, student app) is built unless approved.

### Product Roadmap

#### Sprint 0 - Project hygiene
Rename starter to StudyHub, add CI workflow, create dev and staging branches.
**Deliverable:** Clean green baseline on dev with correct project names.

#### Sprint 1 - auth-tenancy
Tenant (library) model, owner login, refresh tokens, roles, authenticate/authorize, shared tenant plugin.
**Deliverable:** Owner logs in; tenant isolation proven by tests.

#### Sprint 2 - library-setup
Halls, seats, shifts, fee plans.
**Deliverable:** Owner configures the library layout and pricing.

#### Sprint 3 - students-admission
Student records, admission, membership with seat + shift allocation, conflict prevention, seat change, pause, exit.
**Deliverable:** Owner admits a student and assigns a seat without double booking.

#### Sprint 4 - fees-payments
Record payments (cash/UPI), partial and advance payments, receipts, reversals, dues per student.
**Deliverable:** Owner collects fees and sees accurate dues.

#### Sprint 5 - renewals-dashboard
Expiring and expired memberships, defaulters list, seat auto-release after grace period, owner dashboard.
**Deliverable:** Owner sees who to chase today and how the library is doing.
**GATE:** Pilot with 1 to 2 real libraries. Pause for feedback before Sprint 6.

#### Sprint 6 - attendance-reports
Manual attendance (check-in/out, auto check-out at closing), expense entry, basic reports with export.
**Deliverable:** Daily attendance and monthly report for the owner.

#### Sprint 7 - super-admin
Tenant onboarding and approval, SaaS plans, suspend/reactivate, platform overview.
**Deliverable:** Super Admin can onboard and manage libraries without a seed script.

### Progress log (Antigravity appends one line per finished sprint or module)
-

---

## Part C — First message of every session

```
Read docs/master-prompt.md first (Part A rules and Part B project master prompt), then AGENTS.md. Follow them strictly. When I say "Start Sprint 1", begin with architecture, database design, user stories, APIs and an implementation plan, and wait for my approval before writing any code.
```
