# AntiFraud System

Banking API that hardens account access against takeover fraud: two-step e-mail
verification before a session exists, short-lived server-side sessions, and a
queryable audit record of every access attempt.

[![Tests](https://github.com/MarcosVOS/antifraud/actions/workflows/test.yml/badge.svg)](https://github.com/MarcosVOS/antifraud/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
![Java](https://img.shields.io/badge/Java-21-007396)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-6DB33F)

Built in about three weeks (May–June 2025) by [a team of five](https://github.com/MarcosVOS/antifraud/graphs/contributors)
for a Bradesco-sponsored challenge. Java 21 · Spring Boot 3.4.5 · PostgreSQL 17 · Docker.

**My part:** project and CI setup, the Customer domain, the two-step
authentication flow, and the access-audit trail — details in
[What I built](#what-i-built).

## Why this exists

Account takeover is usually visible at the access boundary before it is visible
in the money. A transfer that looks ordinary in isolation looks very different
next to "third failed password from a new IP, nine minutes ago".

So this API treats the login path as the product, not as plumbing:

- A password alone never produces a session. It produces a one-time token sent
  to the customer's registered e-mail, valid for 15 minutes.
- Every attempt — success and failure — is written to an `access_log` row with
  IP, user agent, HTTP method, path, session id and a typed outcome
  (`SUCCESS-TOKEN_SENT`, `FAILURE-INVALID_CREDENTIALS`, `FAILURE-EMAIL_MISMATCH`,
  `FAILURE-SESSION_NOT_FOUND`, …). That record is a database table, not a log
  line, so it is queryable and joinable to the customer.
- Transactions carry type-specific invariants that are checked before anything
  is persisted.

What it is **not**: there is no fraud scoring, no rules engine and no model.
"Anti-fraud" here means prevention plus auditability — the substrate a detector
would read from, not the detector.

## The login path

```mermaid
sequenceDiagram
    actor C as Client
    participant API as AntiFraud API
    participant DB as PostgreSQL
    participant M as Azure Communication Services

    C->>API: POST /auth/login {email, password}
    API->>DB: find customer by e-mail, compare BCrypt hash
    alt credentials rejected
        API->>DB: INSERT access_log (LOGIN, FAILURE-INVALID_CREDENTIALS, ip, ua)
        API-->>C: 401 Invalid credentials
    else credentials accepted
        API->>M: send one-time token (TTL 15 min)
        API->>DB: INSERT access_log (LOGIN, SUCCESS-TOKEN_SENT, ip, ua)
        API-->>C: 200 Verification token sent to email
    end

    C->>API: POST /auth/verify-token {email, token}
    API->>API: consume token once, check it belongs to this e-mail
    API->>DB: INSERT access_log (LOGIN, SUCCESS-TOKEN_VALIDATED, ip, ua)
    API-->>C: 200 {sessionId}  (TTL 1 h)
```

## Run it

Docker is the only prerequisite. The `.env` step is required — `compose.yml`
reads `env_file: .env`, and `.env` is gitignored.

```bash
git clone https://github.com/MarcosVOS/antifraud.git
cd antifraud
cp default.env .env
docker compose up --watch
```

`--watch` syncs `./src` into the container and restarts the app on save.

| Service | URL | Notes |
| --- | --- | --- |
| API | http://localhost:8080 | `GET /` returns `the application is ok` |
| OpenAPI UI | http://localhost:8080/swagger-ui.html | springdoc 2.8.8 defaults; raw spec at `/v3/api-docs` |
| Health | http://localhost:8080/actuator/health | Spring Boot Actuator |
| pgAdmin | http://localhost:8888 | credentials from `.env` |
| PostgreSQL | localhost:5432 | database `antiFraudSystem` |

E-mail delivery needs `AZURE_COMMUNICATION_SERVICE_ENDPOINT` and
`AZURE_COMMUNICATION_SERVICE_ACCESS_KEY` in `.env`; they ship empty. Without
them `/auth/login` still records the attempt and still returns 200 — the token
just never arrives, so read it from the `access_log` table or the app logs to
continue the flow locally.

Tests:

```bash
docker compose exec app ./mvnw test   # inside the container
./mvnw test                           # locally, needs JDK 21
```

Seed the database with realistic Brazilian fake data (`faker`, `requests`):

```bash
pip install faker requests
python scripts/popular_banco_geral.py
```

## Try it

Ready-to-run request collections live in [`requests/`](requests) as `.http`
files (IntelliJ HTTP Client / VS Code REST Client), grouped by resource.

```bash
# 1. create a customer (CPF is validated with the Brazilian check digits)
curl -X PUT -X POST localhost:8080/customers -H 'Content-Type: application/json' -d '{
  "name": "Ana Souza",
  "cpf": "529.982.247-25",
  "dateOfBirth": "1995-04-12",
  "email": "ana@example.com",
  "phone": "11987654321",
  "address": {"street":"Rua A","number":"100","neighborhood":"Centro",
              "city":"Sao Paulo","state":"SP","zipCode":"01001-000"},
  "password": "s3nh4-forte"
}'

# 2. open an account for that customer
curl -X POST localhost:8080/accounts/newaccount -H 'Content-Type: application/json' -d '{
  "account_number": "000123", "agency": "0001", "balance": 1500.00,
  "account_type": "CORRENTE", "account_status": "ATIVA",
  "customerId": "<customer-uuid>"
}'

# 3. step one: password -> token by e-mail
curl -X POST localhost:8080/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"ana@example.com","password":"s3nh4-forte"}'

# 4. step two: token -> session
curl -X POST localhost:8080/auth/verify-token -H 'Content-Type: application/json' \
  -d '{"email":"ana@example.com","token":"<uuid-from-email>"}'
# -> {"sessionId":"..."}

# 5. what the audit trail recorded
curl localhost:8080/auth/session/<sessionId>
```

## API surface

| Group | Endpoints |
| --- | --- |
| Auth | `POST /auth/login` · `POST /auth/verify-token` · `GET /auth/session/{sessionToken}` |
| Customers | `GET /customers` · `GET /customers/{id}` · `POST /customers` · `PUT /customers/{id}` · `DELETE /customers/{id}` |
| Accounts | `GET /accounts/{id}` · `POST /accounts/newaccount` · `PUT /accounts/updateAccount/{id}` · `DELETE /accounts/deleteAccount/{id}` |
| Transactions | `GET /transactions` · `GET /transactions/{id}` · `POST /transactions` · `POST /transactions/payment` · `PUT /transactions/{id}` · `DELETE /transactions/{id}` |
| Access logs | `GET /logs/{id}` · `POST /logs` · `DELETE /logs/{id}` |
| Ops | `GET /` · `GET /info` · `POST /sendmailTest` |

Full schemas, examples and status codes: the Swagger UI above. Auth endpoints
carry `@Operation` / `@ApiResponses` annotations; the CRUD groups do not yet.

## How it's put together

A single Spring Boot module, conventional layering, package
`com.bradesco.antifraud`:

```
controller → service → repository (Spring Data JPA) → PostgreSQL
```

Where the fraud-relevant logic actually lives:

| Concern | Where |
| --- | --- |
| Two-step auth, outcome taxonomy | `controller/AuthController` |
| One-time tokens (15 min) | `service/TokenService` |
| Sessions (1 h) | `service/SessionService` |
| Audit record enrichment (IP, UA, session, method) | `service/AccessLogService` |
| Transaction invariants | `service/TransactionService#validate` |
| Password hashing (BCrypt) | `security/SecurityConfig` + `service/CustomerService` |

Transaction invariants, by type — violations return `409 Conflict` with a
reason instead of a generic 400:

| Type | Source account | Destination account |
| --- | --- | --- |
| `DEPOSITO` | — | required |
| `SAQUE` | required | — |
| `TRANSFERENCIA` | required | required |
| `PAGAMENTO` | required | — |

## Technical decisions

**Second factor over e-mail, not SMS or TOTP.** Azure Communication Services
was already available to the team and needs no enrolment step, which mattered
for a three-week build with live demos. *Trade-off:* e-mail is a weaker channel
than TOTP and gives no offline second factor. The token generation and delivery
sit behind `TokenService` and `EmailService`, so swapping the channel is a
replacement of one service, not of the flow.

**Opaque server-side sessions instead of JWT.** The point of the project is
stopping a takeover that is already in progress, and a stateless JWT cannot be
revoked before it expires. An opaque id looked up server-side can. *Trade-off:*
it needs shared state, which is the weakest part of the current implementation
(see limitations).

**Audit as a first-class entity, not application logs.** `access_log` is a
table with a foreign key to `customers`, so "failed attempts for this customer
in the last hour from a new IP" is a query, not a log search — which is what a
rules engine would need. *Trade-off:* a database write on the hot login path,
and no retention policy.

**Invariants in the service layer, not in database constraints.** The four
transaction types have genuinely different shapes, and the service can return a
specific reason per violation. *Trade-off:* nothing enforces them against a
direct write to the table.

**`ddl-auto=update` instead of Flyway.** Deliberate speed trade for the
timebox: the schema moved almost daily. *Trade-off:* no reproducible schema
history and no safe production path. This is the first thing I would change.

## Tests and CI

20 test methods across 10 classes, run on an H2 in-memory database via a
separate test profile (`src/test/resources/application.properties`,
`ddl-auto=create-drop`). Controller tests use a `@TestConfiguration` that
replaces the security filter chain.

Coverage is uneven and worth stating plainly: `AccountService` is the best
covered (9 cases, including the not-found and already-exists paths);
`CustomerService`, the mapper and the controllers have smoke-level coverage;
**the auth flow and `processTransaction` have no tests at all.** There is no
coverage gate in CI.

Two workflows:

- [`test.yml`](.github/workflows/test.yml) — JDK 21 (Temurin), cached Maven
  repository, `./mvnw test` on every push and pull request to `main`.
- [`main_antifraud.yml`](.github/workflows/main_antifraud.yml) — `mvn clean
  install`, JAR artifact, then OIDC login and deploy to an Azure Web App on
  push to `main`.

## Known limitations

Written against the code as it stands, not as a roadmap wishlist.

1. **No endpoint is actually protected.** `SecurityConfig` disables CSRF and
   permits every request. Sessions are issued and recorded but never enforced
   by a filter, so the audit trail is accurate while the authorization it
   describes is not applied. Closing this means a filter that resolves the
   session id and populates the `SecurityContext`.
2. **Token and session stores are in-memory `ConcurrentHashMap`s.** They do not
   survive a restart and do not work behind more than one instance — directly
   at odds with the revocable-session decision above. Redis or a table is the
   fix.
3. **The verification token is a raw UUID in the e-mail subject line.** The
   six-digit `SecureRandom` code is written but commented out in
   `AuthController`. Subject lines leak into notifications and previews.
4. **Balance updates in `processTransaction` are wrong and not atomic.** The
   origin/destination balance variables are swapped, the `DEPOSITO` branch
   debits the origin, and the two `updateAccount` calls are not wrapped in a
   transaction, so a partial failure leaves the pair inconsistent. There is a
   `// o balance de quem envia não está sendo subtraido corretamente` comment
   in the code marking it.
5. **Two transaction validations have inverted conditions.** For `DEPOSITO`
   and `SAQUE` the guard throws when the account is *absent* while the message
   says it should be absent, so both types currently require both accounts.
6. **`POST /customers` and `PUT /customers/{id}` accept and return the JPA
   entity**, which serialises the BCrypt hash back in the response. These two
   endpoints need the response DTO the rest of the API already has.
7. **Smaller items:** the domain model mixes English class names with
   Portuguese field names (`contaDeOrigem`, `valor`, `tipo`); `AccountDTO` and
   `AccountDto` both exist; `/accounts` uses verb-in-path routes
   (`/newaccount`, `/updateAccount/{id}`); `TransactionController` and
   `TransactionService` still carry debug `System.out.println` calls.

## What I built

Of 138 commits across five contributors, mine were:

- **Project and infrastructure setup** — the Spring Boot skeleton, Docker
  Compose with PostgreSQL and pgAdmin, container live reload, `default.env`,
  and both GitHub Actions workflows (test on PR, deploy to Azure).
- **Customer domain** — `Customer`/`Address` entities with Bean Validation
  (including Hibernate's `@CPF`), repository, service, controller, and the
  `GlobalExceptionHandler` that turns validation and runtime failures into
  consistent error responses.
- **The two-step authentication flow** — `/auth/login`, `/auth/verify-token`
  and `/auth/session/{token}`, `TokenService`, `SessionService`, BCrypt
  hashing in `CustomerService`, and token delivery through
  `EmailService`.
- **The audit trail** — enriching `AccessLog` and the logging path with IP,
  session id, HTTP method and the `SUCCESS-*`/`FAILURE-*` outcome taxonomy,
  plus fixing the entity's UUID generation and join mapping.
- **Test and documentation groundwork** — the H2 test profile,
  `TestSecurityConfig`, the first service and controller tests, the `.http`
  request collections, and the Python seeding scripts.

Transactions, accounts and the e-mail service internals were built by
teammates; see the [contributors graph](https://github.com/MarcosVOS/antifraud/graphs/contributors)
and the pull request history.

## License

[MIT](LICENSE) © 2025 Marcos Vinicius Oliveira Silva and contributors.
