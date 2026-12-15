# LifecycleZero

[![XERJ Corpus Hub Contributor](https://hub.xerj.org/contributors/HamzaKhanBUIC/badge.svg)](https://hub.xerj.org/contributors/HamzaKhanBUIC)

> A Next.js + DynamoDB console that ingests signed telemetry from workstations, flags risky local-AI processes, and lets an admin isolate a host in one atomic transaction — because security teams have no view of what local LLMs do on developer laptops.

**Status:** Hackathon prototype (security hardening & unit tests merged via PR #1, Oct 28, 2026) · Jun–Aug 2026 (hardened Oct 2026), by Hamza Imran
**Reference Implementation:** Commit [`34ea4803da`](https://github.com/HamzaKhanBUIC/LifecycleZero-Database-Level-Local-AI-Governance-Threat-Isolation/commit/34ea4803dadb954ba511a533fee4a099ff6ec415) (13-file multi-tenant session auth isolation via `requireTenant()`) was selected as a public reference implementation on [XERJ Corpus Hub](https://hub.xerj.org/contributors/HamzaKhanBUIC).
**Demo:** [Video](https://youtu.be/o0Iphx-f4z8) · [Live app](https://lifecycle-zero.vercel.app)

---

## Architecture & Workflow

```mermaid
graph TD
    Agent["scripts/lifecycle-agent.ts"] -->|HMAC-signed telemetry| API["POST /api/ingest"]
    API -->|risk evaluation| Eval["src/lib/ai.ts: heuristics + optional Ollama"]
    API --> DDB[(DynamoDB single table)]
    API -.->|queue| SQS[SQS] -.-> Worker["scripts/telemetry-worker.ts (ECS Fargate)"]
    Console["SOC console (Dashboard.tsx)"] -->|server actions| DDB
    Console -->|manual isolate / restore| DDB
    DDB --- Export["/api/export/audit, /api/export/audit/csv"]
```

1. The agent samples the host and posts telemetry to `/api/ingest`.
2. The gateway evaluates risk with tiered heuristics, optionally calling a local Ollama model (`src/lib/ai.ts`), and writes alerts.
3. An admin reviews alerts in the console and isolates an asset. Isolation updates the asset and writes an audit record in one `TransactWriteCommand` (`src/lib/dao.ts`).
4. An isolated host gets `403 FORBIDDEN_ISOLATED` on its next ingest call.

Isolation is a manual action in the console (single or bulk). Detection only raises alerts; nothing isolates a host automatically.

## Key Features

- **Single-table DynamoDB design:** tenant data keyed by `PK = TENANT#<TenantId>`; GSI1 for employee-to-state lookups; GSI2 as a sparse index holding only alerts (`scripts/provision-db.ts`).
- **Write sharding:** telemetry is spread over 10 shards, `TENANT#<id>#TELEMETRY#SHARD#<0-9>` (`src/app/api/ingest/route.ts`).
- **Signed ingest:** telemetry carries an HMAC-SHA256 signature, checked with a timing-safe compare; the hardware UUID is compared as a string when the request includes one.
- **Atomic isolate + audit:** one transaction changes asset status and writes the audit entry.
- **90-day TTL:** telemetry items carry an expiry timestamp; the table has TTL enabled.
- **Audit export:** `/api/export/audit` (JSON) and `/api/export/audit/csv` (CSV).
- **Risk evaluation:** heuristic rules with an optional local Ollama model and an offline fallback.

## Quickstart & Installation

### Prerequisites
- Node.js 20.9 or newer (required by Next.js 16)
- Docker, for DynamoDB Local

### Setup
```bash
git clone https://github.com/HamzaKhanBUIC/LifecycleZero-Database-Level-Local-AI-Governance-Threat-Isolation.git
cd LifecycleZero-Database-Level-Local-AI-Governance-Threat-Isolation
npm install

npm run db:local              # DynamoDB Local on :8000 (runs docker; keep this terminal open)
npm run db:provision-local    # create table and indexes
npm run db:seed-local         # seed test data

npm run dev                   # terminal 2: Next.js dev server
npm run worker                # terminal 3: queue worker
npm run agent                 # terminal 4: local telemetry agent
```

The README commands were read against `package.json` scripts; they have not been re-run for this documentation pass.

## Configuration & Environment

Copy [`.env.example`](.env.example) to `.env.local` and fill in values (documented from code in `src/` and `scripts/`). Endpoints configured with required secrets fail closed (`HTTP 500`) when unset.

| Variable | Used for |
| :--- | :--- |
| `DB_LOCAL` | `true` points the DynamoDB client at DynamoDB Local (set by the npm scripts) |
| `DYNAMODB_TABLE` | Table name |
| `AWS_REGION` | AWS region |
| `AWS_KMS_KEY_ARN` | Optional KMS key used when provisioning the table and SQS queue (`scripts/provision-*.ts`) |
| `SQS_QUEUE_URL` | Optional SQS queue URL for async telemetry worker processing |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk sign-in and session auth |
| `NEXT_PUBLIC_SKIP_CLERK` | `"true"` disables Clerk for local development (only the default sandbox tenant is reachable) |
| `STRIPE_WEBHOOK_SECRET`, `CLERK_WEBHOOK_SECRET` | Required webhook signing secrets (`CLERK_WEBHOOK_SIGNING_SECRET` also accepted) |
| `AGENT_API_KEY` | Required global enrollment key shared with endpoint agents for `/api/ingest` |
| `INGEST_URL`, `TENANT_ID` | Agent: where to post and which tenant |
| `OLLAMA_HOST`, `OLLAMA_MODEL`, `OLLAMA_ALLOWED_HOSTS` | Local model endpoint, model name (default `llama3`), and SSRF host allow-list |
| `ADMIN_ROTATION_SECRET` | Required admin token (`X-Admin-Token`) for `/api/webhooks/rotate-key` |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Optional rate-limit backing store (falls back to in-memory store when unset) |

## Testing & Verification

```bash
npm test                    # 21 Vitest unit tests across 3 files (mocked DynamoDB/Clerk)
npm run lint                # ESLint
npx tsc --noEmit            # TypeScript typecheck
npm run build               # Next.js production build
npm run test:integration    # integration script; requires DynamoDB Local (npm run db:local)
```

- **Unit tests (`tests/unit/`):** 21 Vitest tests across 3 files ([`ingest.test.ts`](tests/unit/ingest.test.ts): 4 tests, [`tenant.test.ts`](tests/unit/tenant.test.ts): 9 tests, [`webhooks.test.ts`](tests/unit/webhooks.test.ts): 8 tests) covering fail-closed `/api/ingest` and `/api/webhooks/rotate-key`, `requireTenant()` session/sandbox isolation and `upgradeTenantPlanAction`, and Stripe/Clerk webhook signature verification.
- **CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `npm run lint`, `npm test`, and `npm run build` on pushes and PRs to `main` (green on `main`).
- **Integration script:** `scripts/test-integration.ts` runs against a live DynamoDB Local instance.

## Architectural Decisions & Trade-offs

- **Single table over several tables:** one table with tenant-prefixed keys keeps tenant queries to one partition key and lets the sparse GSI2 serve alert queries without scans. The cost is a harder-to-read key scheme.
- **Shards over a single telemetry partition:** 10 shards spread burst writes at the cost of fan-out reads.
- **Heuristics first, LLM optional:** rules give a deterministic result with no model; Ollama adds judgment for unfamiliar processes.
- **Manual isolation:** an admin decides, which avoids automatic false-positive lockouts.

## Limitations & Roadmap

- **Demo endpoint file/network events are simulated.** In `scripts/lifecycle-agent.ts`, CPU, RAM, the process list and hardware UUID are read from the host, while `filesAccessed` and `networkEgress` are generated with `Math.random()` (about 15% of samples are synthetic "threats").
- **"Hardware attestation" is a string compare** of the UUID, skipped if the request omits it. It is not cryptographic attestation.
- **Detection does not isolate.** Isolation is a manual console action.
- **Audit exports are tenant-scoped.** `/api/export/audit` and `/api/export/audit/csv` call `requireTenant()` (`401` when signed out) and export only the caller's session or selected sandbox tenant.
- **Sandbox demo mode:** `?demo=true` or the sandbox cookie exposes only the fixed public sandbox tenants (`org_demo_123`, `org_fintech_456`, `org_healthco_789`); do not put real data in the public sandbox.
- **Phase 1 security hardening is merged on `main`** ([PR #1](https://github.com/HamzaKhanBUIC/LifecycleZero-Database-Level-Local-AI-Governance-Threat-Isolation/pull/1), merged Oct 28, 2026): added `requireTenant()` session-only tenant derivation, Stripe/Clerk webhook verification, fail-closed `AGENT_API_KEY` and `ADMIN_ROTATION_SECRET` checks, Ollama SSRF allow-listing (`OLLAMA_ALLOWED_HOSTS`) without TLS bypass, removal of pre-filled sign-in credentials, and Vitest unit tests.
- **Remaining prototype limitations:** Enrollment keys (`AGENT_API_KEY`) are global rather than per tenant, `/api/webhooks/rotate-key` stubs AWS Secrets Manager persistence for demo inspection, and the rate limiter falls back to an in-memory per-instance map when Upstash Redis is unset.
- The dashboard checks Ollama connectivity from the browser while risk evaluation runs on the server, so a developer's local Ollama model cannot be reached from a hosted deployment.

## License

MIT. See [LICENSE](LICENSE).
