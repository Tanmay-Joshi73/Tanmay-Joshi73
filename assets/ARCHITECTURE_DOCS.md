# Backend Architecture SVG Documentation

This directory contains the SVG-powered backend architecture visualization integrated directly into the GitHub profile README (`README.html`).

## Asset Structure

- [`architecture-overview.svg`](./architecture-overview.svg) — Master horizontal pipeline (`CLIENT → NGINX → AUTH → SERVICE → DATA → EVENTS`) with an automated 20-second CSS `@keyframes` lifecycle that highlights each component and displays its internal processing stages, code snippet, and failure/async branches.
- `components/`
  - [`nginx.svg`](./components/nginx.svg) — API Gateway routing, TLS termination, rate limiting, `nginx.conf` snippet, and `404`/`429` failure paths.
  - [`auth.svg`](./components/auth.svg) — JWT extraction, signature & `exp` verification, RBAC permission checks, `JwtAuthGuard`, and `401`/`403` branches.
  - [`service.svg`](./components/service.svg) — NestJS Controller → DTO Validation → Service Layer → Business Rules → Repository → Database + `createOrder` example.
  - [`data.svg`](./components/data.svg) — Redis cache-aside (`HIT` vs `MISS`), PostgreSQL fallback, `EX 300` TTL population, invalidation, and `getProduct` snippet.
  - [`events.svg`](./components/events.svg) — Kafka producer (`order.created`), topic partitions, independent consumer groups (Notification, Payment, Analytics), retry/DLQ, and sync vs async distinction.
- `workflows/`
  - [`request-lifecycle.svg`](./workflows/request-lifecycle.svg) — 11-step end-to-end trace showing `HTTP 201 Created` returning before asynchronous Kafka consumers finish.
  - [`authentication-flow.svg`](./workflows/authentication-flow.svg) — Focused JWT + RBAC decision flow.
  - [`cache-flow.svg`](./workflows/cache-flow.svg) — Focused Redis Cache Hit / Miss flow.
  - [`kafka-event-flow.svg`](./workflows/kafka-event-flow.svg) — Focused Kafka fan-out & DLQ flow.
- `previews/`
  - [`architecture-preview.png`](./previews/architecture-preview.png) — Static PNG preview of the pipeline.

## GitHub README Compatibility & Fallback Behavior

| Feature / Interaction | In GitHub README (`<img>`) | Direct SVG View (Browser Tab) | Fallback Used in README |
|---|---|---|---|
| **CSS `@keyframes` Animations** (packet travel, dashed flow, stage spotlight) | **Supported** | **Supported** | Auto-cycles through all 5 stages in `architecture-overview.svg` |
| **JavaScript / React / `<iframe>`** | **Blocked** (stripped by GitHub & `<img>` sandbox) | Not used | Zero JS in all SVGs |
| **CSS `:hover` Node Switching** (`:has(#node-*:hover)`) | **Not forwarded** by browsers into `<img src="*.svg">` | **Supported** (hovering a node pins its detail panel; hovering `request-lifecycle.svg` pauses it) | Native GitHub `<details>`/`<summary>` accordions right below the overview SVG open each dedicated component & workflow SVG inline |
| **Play / Pause / Reset / Replay Buttons** | **Not interactive** inside `<img>` | Hover-to-pause supported | Continuous loop + per-workflow `<details>` views |
