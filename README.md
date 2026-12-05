# RondiTrack

[![CI](https://github.com/AndiswaMbonambi08/RondiTrack/actions/workflows/ci.yml/badge.svg)](https://github.com/AndiswaMbonambi08/RondiTrack/actions/workflows/ci.yml)

A full-stack stokvel contribution and payout tracker built with **C#, ASP.NET Core, PostgreSQL, React and Next.js**.

RondiTrack models a rotating savings group: members record contributions, treasurers review activity, and authorised users close contribution cycles and record payouts. The project explores API design, group-level permissions, duplicate-request handling, automated testing and web client integration.

**Status:** Development project. Not presented as a production payment platform. Contributions and payouts are records within the application, not a claim of bank or payment-gateway integration.

## Main features

- Stokvels, memberships and roles scoped to each stokvel.
- Contribution cycles, contribution records, arrears and payout records.
- Invite-code preview and a three-step joining flow.
- Proof-of-payment uploads with restricted download access.
- Cycle-close previews and scheduled cycle closing.
- React and Next.js clients using the same API.
- API validation, structured error responses, logging and health checks.

## Technology

| Area | Stack |
| --- | --- |
| API | ASP.NET Core 10, C#, FluentValidation |
| Data | PostgreSQL 17, Entity Framework Core 10 |
| Authentication | JWT access tokens and rotating refresh tokens |
| Web clients | React, TypeScript, Vite; Next.js 16 |
| Styling | Tailwind CSS, shadcn/ui |
| API contract | OpenAPI and generated TypeScript types |
| Backend tests | xUnit, WebApplicationFactory, Testcontainers |
| Frontend tests | Vitest, React Testing Library, Mock Service Worker |
| Diagnostics | OpenTelemetry, liveness and readiness checks |
| Development and CI | Docker, Docker Compose, GitHub Actions |

## Design decisions

### Permissions belong to the stokvel

A user can be a member of one group and a treasurer of another. Group permissions are checked against membership data rather than assuming that one global role applies everywhere.

### Contribution recording needs retry handling

Contribution requests use an `Idempotency-Key` so retrying the same request can return the original result rather than create a second record. Database constraints provide additional duplicate-record protection.

### Money is represented in cents

Amounts are stored as integer cents rather than floating-point values. Payout recording uses a database transaction, and edited entities use PostgreSQL optimistic concurrency checks.

### Preview and close share calculation logic

Cycle-close previews and the scheduled close use the same arrears calculation logic. Conditional database updates help coordinate cycle closing when workers overlap. This is an implementation approach, not a blanket guarantee of exactly-once behaviour in every deployment.

### Clients share an API contract

The project contains TypeScript types generated from the OpenAPI document and a standalone strict compile check. Coverage is not complete: the Next.js README documents handwritten types for newer history/activity endpoints because its schema has not been regenerated. Keep generated schemas and handwritten types aligned with endpoint changes.

## Repository structure

```text
RondiTrack.Domain/      Entities and business rules
RondiTrack.Infrastructure/ EF Core context, repositories and migrations
Endpoints/              API endpoints
Authorization/          Permission policies and handlers
Services/               Application services
Jobs/                   Scheduled processing
ErrorHandling/          Central error handling
RondiTrack.Tests/       Backend tests
clients/typescript/     Generated API types and contract checks
web/                    React client
web-next/               Next.js client
docs/proofs/            Captured checks and test output
```

The documented dependency direction is API → Infrastructure → Domain. The Domain project has no package references.

## Run locally

### Requirements

- Git
- Docker with Docker Compose
- Node.js and npm to run either web client locally
- A compatible .NET SDK to run backend tests outside Docker

### Start the API and database

```bash
git clone https://github.com/AndiswaMbonambi08/RondiTrack.git
cd RondiTrack
```

Create `.env` from `.env.example`:

```bash
# macOS / Linux
cp .env.example .env
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

Set the required values in `.env`:

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `JWT_SIGNING_KEY`: at least 32 characters
- `SEED_DEMO_PASSWORD`: at least 12 characters

Use local development values and do not commit `.env` or credentials.

```bash
docker compose up --build
docker compose ps
```

Use the API port reported by Compose, normally `8080`.

| Resource | Default local URL |
| --- | --- |
| API reference | http://localhost:8080/scalar/v1 |
| OpenAPI document | http://localhost:8080/openapi/v1.json |
| Liveness | http://localhost:8080/health/live |
| Readiness | http://localhost:8080/health/ready |

### Demo accounts

Development seed accounts use fictional data and the `SEED_DEMO_PASSWORD` you configured.

| Account | Scenario |
| --- | --- |
| thandiwe@example.com | Admin of Ubuntu Savings Circle |
| sipho@example.com | Member of Ubuntu Savings Circle and treasurer of Umoja Family Fund |
| nomsa@example.com | Admin of Umoja Family Fund |
| lindiwe@example.com | Inactive account |
| admin@example.com | Platform administrator |

### Run the React client

With the API running on port 8080:

```bash
cd web
npm install
npm run generate:api
npm run dev
```

The generation script fetches OpenAPI from `http://localhost:8080`. Adjust the script if you use another API port. Configure `Cors:AllowedOrigins` to match the React client origin.

### Run the Next.js client

```bash
cd web-next
npm install
```

Copy `.env.example` to `.env.local`. Set `API_BASE_URL` to the running API address, for example `http://localhost:8080` when using the default Compose port. The example file currently uses port 5051, so check it against your actual configuration.

Generate a session secret locally:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

Put the generated value in `SESSION_SECRET` inside `.env.local`. Do not commit this file or share the secret.

```bash
npm run dev
```

There is no `generate:api` script in the Next.js package. Its own README documents handwritten types for newer history/activity endpoints.

## Suggested demonstration

1. Sign in with a development account and view its stokvel memberships.
2. Open a contribution cycle and record a contribution.
3. Retry a contribution request with the same idempotency key and body.
4. Compare member and treasurer permissions.
5. Preview a cycle close and inspect the calculated arrears.
6. Explore validation and error responses in the API reference.

Use fictional data for demonstrations.

## Authentication and error handling

The API uses short-lived JWT access tokens and rotating refresh tokens. The React client holds access tokens in memory. The Next.js client uses server-side API calls and an encrypted HttpOnly session cookie.

Errors use `application/problem+json`, with a correlation ID for troubleshooting. Examples include validation errors, permission failures, duplicate contributions, concurrency conflicts and rate-limit responses.

Authentication and deployment settings still require review before any public deployment. See the limitations below.

## Testing

```bash
# Backend
dotnet test

# React client
cd web
npx vitest run

# Generated TypeScript contract check, from the repository root
cd clients/typescript
npm run verify
```

The project includes backend unit and integration tests, frontend tests, and generated-type checks. Testcontainers-based integration tests require Docker. Consult the current CI run for execution results rather than treating a test count as proof of correctness.

The current CI workflow defines:

- A .NET restore, Release build and backend test job.
- Next.js linting, type checks and Vitest runs in UTC and Africa/Johannesburg.
- A Playwright end-to-end job after the backend and Next.js checks succeed.
- A Docker-image build gated on backend tests only, not the Next.js or end-to-end jobs.

The workflow does not explicitly run the React `web/` test suite or the standalone `clients/typescript` verification command. These are manual checks until added to CI. Workflow configuration is not evidence that the latest run passed.

## Diagnostics

- OpenTelemetry traces, metrics and logs.
- A liveness endpoint and a PostgreSQL-backed readiness endpoint.
- Correlation IDs in error responses.
- Logging designed to avoid including passwords, tokens and personal details.

Telemetry export is configured through `OTEL_EXPORTER_OTLP_ENDPOINT`. Any unauthenticated local diagnostics dashboard must remain local. These measures are not a legal-compliance or security certification.

## Known limitations

- Some role changes currently require database updates rather than an API endpoint.
- Access tokens remain valid until expiry; immediate access-token revocation is not implemented.
- Concurrent refreshes from separate browser tabs can trigger reuse detection and sign the user out.
- The invite-code guessing endpoint needs rate limiting.
- Login rate limiting by IP can affect users sharing a network.
- Rate limiting requires review for multi-instance deployment. Idempotency records already use the PostgreSQL-backed `EfIdempotencyStore`; concurrent-request and recovery behaviour still deserve testing.
- User persistence has two sources of truth: `MirroringUserRepository` reads from memory and inserts a database copy, but does not mirror updates or deletes. Authentication reads credentials from the database. Moving user management fully to EF Core is a priority.
- Proof-of-payment files are stored in the database, up to 5 MB each.
- Test database isolation needs review for tests that do not use Testcontainers.
- Before-and-after query-plan evidence for the paging index has not yet been captured.
- Deletion behaviour needs attention: deleting a stokvel can leave cycles, and deleting a user can leave memberships.

## Before production use

This project needs further engineering and review before handling real users or sensitive financial records:

- Disable development seed data and public API documentation as appropriate.
- Configure HTTPS, trusted proxy handling and allowed origins.
- Use a secret manager instead of local environment files.
- Review shared rate limiting and test concurrent duplicate-request handling with the existing PostgreSQL-backed idempotency store.
- Run migrations as a controlled deployment step.
- Resolve user-persistence and deletion-lifecycle limitations.
- Review upload validation, access control, retention and backup procedures.
- Add operational alerting and review log retention and sampling.
- Validate security, failure handling and recovery through testing.

## Screenshots and captured examples

Existing image references below were checked against the repository tree during the static review. They are captured examples, not a substitute for running the current application and tests. Missing screenshots are preserved as comments rather than displayed as broken images.

### API error responses

![400 Bad Request response in Scalar](screenshots/400-bad-request.jpeg)

![404 Not Found response in Scalar](screenshots/404-not-found.jpeg)

![409 Conflict response via PowerShell](screenshots/409-conflict.png)

### Payout tracing

![Payout trace: payout.process with its SQL spans nested beneath it](docs/screenshots/payout-trace.png)

### Mobile layouts

<!-- Screenshot pending upload: ![360 px, light theme](docs/screenshots/360-light.png) -->

<!-- Screenshot pending upload: ![360 px, dark theme](docs/screenshots/360-dark.png) -->

### Query cache after sign-out

![TanStack Query Devtools after sign-out: no query for the previous member's stokvel](docs/screenshots/devtools-no-stokvel-a.png)

### Timer cleanup comparison

With cleanup:

<!-- Screenshot pending upload: ![Console with the timer cleanup in place](docs/screenshots/strictmode-with-cleanup.png) -->

Without cleanup:

<!-- Screenshot pending upload: ![Console with the cleanup removed: two live timers per countdown](docs/screenshots/strictmode-without-cleanup.png) -->

## Project scope

RondiTrack is a practical exploration of full-stack .NET development and the trade-offs involved in modelling a real-world group savings workflow. The focus is on understandable business rules, testable behaviour and documenting what still needs improvement.


