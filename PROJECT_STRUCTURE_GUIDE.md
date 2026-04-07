# Project Structure Guide

This guide explains how to **dissect the boilerplate file-by-file** so you can build confidence quickly.

---

## 0) TL;DR — Where to start first

If you only read 5 files first, read these in order:

1. `README.md` (what stack/features are expected)
2. `apps/backend/cmd/go-boilerplate/main.go` (real app boot flow)
3. `apps/backend/internal/router/router.go` (request lifecycle)
4. `apps/backend/internal/config/config.go` + `.env.sample` (runtime config model)
5. `apps/frontend/src/api/index.ts` (frontend→backend typed API call path)

Then continue with the detailed sequence below.

---

## 1) Monorepo map (what each top folder does)

- `apps/backend`: Go API service (Echo), DB, middleware, jobs, health/docs, integrations.
- `apps/frontend`: React + Vite client app.
- `packages/zod`: shared schemas/types (source of truth for data shapes).
- `packages/openapi`: API contracts + OpenAPI generation from contracts.
- `packages/emails`: React Email templates, exported to backend HTML templates.
- Root (`package.json`, `turbo.json`): workspace/task orchestration.

---

## 2) Exact file-by-file learning order

Use this as a checklist and read in this order.

### A. Root & workspace behavior

1. `README.md`
   - Understand project goals, prerequisites, and default commands.
2. `package.json`
   - Understand top-level scripts and workspaces.
3. `turbo.json`
   - Understand task dependency graph and dev/build behavior.

### B. Backend startup and configuration

4. `apps/backend/README.md`
   - Architecture overview from backend perspective.
5. `apps/backend/cmd/go-boilerplate/main.go`
   - How components are wired during startup/shutdown.
6. `apps/backend/internal/config/config.go`
   - Env loading and typed config structs.
7. `apps/backend/internal/config/observability.go`
   - Logging/New Relic/health-check defaults and validation.
8. `apps/backend/.env.sample`
   - Real env keys you must set.
9. `apps/backend/Taskfile.yml`
   - Dev commands for run/migrations/tidy.

### C. Backend infrastructure layer

10. `apps/backend/internal/server/server.go`
    - DB + Redis + job service initialization.
11. `apps/backend/internal/database/database.go`
    - Postgres pool creation and tracing/logging instrumentation.
12. `apps/backend/internal/database/migrator.go`
    - Migration strategy (embedded SQL + tern).
13. `apps/backend/internal/database/migrations/001_setup.sql`
    - Start writing your tables here.

### D. Router, middleware, and request lifecycle

14. `apps/backend/internal/router/router.go`
    - Global middleware chain, error handler, and rate limit.
15. `apps/backend/internal/router/system.go`
    - Built-in endpoints (`/status`, `/docs`, `/static`).
16. `apps/backend/internal/middleware/middlewares.go`
    - Middleware composition container.
17. `apps/backend/internal/middleware/request_id.go`
    - Request ID propagation.
18. `apps/backend/internal/middleware/context.go`
    - Context logger enrichment and user context extraction.
19. `apps/backend/internal/middleware/tracing.go`
    - New Relic transaction enrichment.
20. `apps/backend/internal/middleware/global.go`
    - Request logging + global error conversion.
21. `apps/backend/internal/middleware/auth.go`
    - Clerk auth middleware for protected routes.
22. `apps/backend/internal/middleware/rate_limit.go`
    - Custom event hook for rate-limit hits.

### E. Handler/service/repository/model pattern

23. `apps/backend/internal/handler/base.go`
    - Generic handler wrapper (bind/validate/log/trace/respond).
24. `apps/backend/internal/handler/handlers.go`
    - Handler registry pattern.
25. `apps/backend/internal/handler/health.go`
    - Full working example of a handler with checks and observability.
26. `apps/backend/internal/handler/openapi.go`
    - API docs page serving.
27. `apps/backend/internal/service/services.go`
    - Service registry pattern.
28. `apps/backend/internal/service/auth.go`
    - Clerk service initialization.
29. `apps/backend/internal/repository/repositories.go`
    - Repository registry scaffold.
30. `apps/backend/internal/model/base.go`
    - Shared base model fields and generic pagination shape.

### F. Error model and validation

31. `apps/backend/internal/errs/http.go`
    - Standard API error response shape.
32. `apps/backend/internal/errs/types.go`
    - Constructors for common HTTP errors.
33. `apps/backend/internal/sqlerr/error.go`
    - SQLSTATE→typed error mapping model.
34. `apps/backend/internal/sqlerr/handler.go`
    - Converts DB errors into user-friendly API errors.
35. `apps/backend/internal/validation/utils.go`
    - Bind + validate + field-level error generation.

### G. Jobs and email integration

36. `apps/backend/internal/lib/job/job.go`
    - Asynq server/client setup and queue priorities.
37. `apps/backend/internal/lib/job/email_tasks.go`
    - Task payload and retry policy definitions.
38. `apps/backend/internal/lib/job/handlers.go`
    - Task handlers that call email client.
39. `apps/backend/internal/lib/email/templates.go`
    - Template enum list.
40. `apps/backend/internal/lib/email/client.go`
    - Resend send flow and template rendering.
41. `apps/backend/internal/lib/email/emails.go`
    - Higher-level email helpers.
42. `apps/backend/templates/emails/welcome.html`
    - Rendered HTML template used at runtime.
43. `packages/emails/src/templates/welcome.tsx`
    - Source React email template used to generate HTML.
44. `packages/emails/package.json`
    - Email template dev/export commands.

### H. Shared contract pipeline (critical for scaling)

45. `packages/zod/src/index.ts`
    - Zod package exports.
46. `packages/zod/src/health.ts`
    - Health response schema.
47. `packages/openapi/src/contracts/health.ts`
    - Route contract that references shared schema.
48. `packages/openapi/src/contracts/index.ts`
    - Main API contract composition.
49. `packages/openapi/src/index.ts`
    - OpenAPI doc generation configuration.
50. `packages/openapi/src/gen.ts`
    - Writes OpenAPI JSON to package + backend static.
51. `apps/backend/static/openapi.json`
    - Served spec consumed by docs page.
52. `apps/backend/static/openapi.html`
    - Scalar docs UI page.

### I. Frontend consumption path

53. `apps/frontend/package.json`
    - Frontend scripts and key dependencies.
54. `apps/frontend/vite.config.ts`
    - Alias mapping to shared packages and env injection.
55. `apps/frontend/src/config/env.ts`
    - Frontend env schema and fail-fast checks.
56. `apps/frontend/src/api/index.ts`
    - Typed API client using shared contracts + Clerk token.
57. `apps/frontend/src/api/types.ts`
    - Contract-derived request typing helper.
58. `apps/frontend/src/main.tsx`
59. `apps/frontend/src/App.tsx`
    - Current UI entry/minimal shell.

### J. Testing utilities (for feature work later)

60. `apps/backend/internal/testing/container.go`
    - Postgres container bootstrap for tests.
61. `apps/backend/internal/testing/server.go`
    - Test server construction.
62. `apps/backend/internal/testing/helpers.go`
    - Shared test helpers.
63. `apps/backend/internal/testing/assertions.go`
64. `apps/backend/internal/testing/transaction.go`

---

## 3) What to do each time you add a feature

1. Add DB migration (`internal/database/migrations`).
2. Add/update zod schema (`packages/zod`).
3. Add/update route contract (`packages/openapi/src/contracts`).
4. Implement backend handler/service/repository.
5. Register route in router.
6. Generate OpenAPI JSON (`packages/openapi` script).
7. Consume route in frontend through typed client.
8. Add tests with `internal/testing` helpers.

---

## 4) Universal code structure used in this boilerplate

For each new module (example: users/orders/projects), keep this pattern:

- **model**: domain structs and shared response shapes
- **repository**: DB queries and persistence details
- **service**: business rules and orchestration
- **handler**: transport-level concerns (HTTP parsing/response)
- **router**: route registration + middleware
- **zod/openapi**: shared contract + docs
- **frontend api**: typed consumption of backend routes

This keeps responsibilities clear and avoids mixing transport, business logic, and persistence concerns.
