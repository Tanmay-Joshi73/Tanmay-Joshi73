# Backend Architecture SVG Documentation

## Overview

This directory contains pure-SVG, zero-JavaScript visualizations for the **"How I Build Systems"** section of the GitHub profile README (`README.html`).

## Asset Inventory

| File | Purpose | Dimensions |
|---|---|---|
| `assets/architecture-overview.svg` | Main horizontal pipeline (`CLIENT → NGINX → AUTH → SERVICE → DATA → EVENTS`) with 25s auto-cycling stage inspector, sync `200 OK` return path, async Kafka branch, and direct-view CSS `:hover` rules | `1100 × 620` |
| `assets/components/nginx.svg` | NGINX API Gateway, routing, rate limiting, `404`/`429` rejection path, and `nginx.conf` snippet | `1000 × 560` |
| `assets/components/auth.svg` | JWT extraction, signature/expiry verification, RBAC guard, `401`/`403` vs `200` branches, and NestJS Guard snippet | `1000 × 580` |
| `assets/components/service.svg` | NestJS Controller → DTO Validation → Service → Business Rules → Repository → DB + `createOrder` snippet | `1000 × 580` |
| `assets/components/data.svg` | Redis Cache-Aside lookup, Cache Hit (`~1ms`), Cache Miss → PostgreSQL → Populate Redis (`EX 300`), and invalidation | `1000 × 580` |
| `assets/components/events.svg` | Kafka Producer, `order.created` topic partitions, independent consumer groups, DLQ, and sync vs async separation | `1000 × 580` |
| `assets/workflows/request-lifecycle.svg` | 11-stage end-to-end request lifecycle showing non-blocking `200 OK` vs async Kafka consumption | `1000 × 520` |
| `assets/workflows/authentication-flow.svg` | Stateless JWT & RBAC decision tree (`401` vs `403` vs `Next`) | `1000 × 460` |
| `assets/workflows/cache-flow.svg` | Redis Cache-Aside read/write & TTL consistency strategy | `1000 × 460` |
| `assets/workflows/kafka-event-flow.svg` | Kafka partition & consumer group offset isolation + DLQ | `1000 × 460` |
| `assets/previews/architecture-preview.png` | Static PNG render of `architecture-overview.svg` | `1100 × 620` |

## GitHub README Compatibility Matrix

GitHub renders README SVGs inside `<img>` tags (proxied via `camo.githubusercontent.com`) and strips `<script>`, `<iframe>`, `<object>`, and inline `<svg>` elements.

| Capability | Inside GitHub README (`<img>`) | Direct SVG View (browser tab) | Fallback Implemented |
|---|---|---|---|
| CSS `@keyframes` animations | **Supported** | **Supported** | Auto-cycles all 5 components over 25s |
| Directional `<marker>` arrows & vector icons | **Supported** | **Supported** | Native SVG `<defs>` markers |
| Zero JavaScript | **Required & Verified** | **Verified** | 100% declarative SVG + CSS |
| CSS `:hover` node switching | **Blocked by `<img>` sandbox** | **Supported** | GitHub-native `<details>` component drawers directly below the overview SVG in `README.html` |
| Interactive Play / Pause / Reset buttons | **Blocked by `<img>` sandbox** | N/A (no JS) | Continuous 25s CSS animation loop + expandable per-component SVGs |

