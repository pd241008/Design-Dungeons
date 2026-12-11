# 🛡️ Security Standards

> **Security is a boundary property, not a feature.** Each trust boundary is a place where
> data changes hands and where a guard is mandatory. Inside a boundary, trust the types.

This is the part of the [engineering standards](../00-foundations/engineering-standards.md) that
decides whether a request gets in: the threat model, auth, secret, and dependency rules.

---

## 🧭 Core Principles

1. **Validate at the edge, trust inside.** Parse and validate every external input once, at
   the boundary (HTTP, CLI, queue, file, network, third-party API). Business logic receives
   typed, trusted data.
2. **Deny by default.** Auth is explicit. A missing check is a denial, not an allow.
3. **Least privilege.** Services, tokens, database roles, and humans get the smallest access
   that does the job.
4. **Fail closed.** An auth, crypto, or validation error rejects the request — it never falls
   through to a permissive path.
5. **No secrets in the repo.** Ever. Not in code, tests, fixtures, logs, or commit history.

> [!IMPORTANT]
> **A guard at the boundary is a fix. A guard in the middle of the domain is usually a
> symptom.** If invalid state keeps reaching the domain, fix the boundary or the type.

---

## 1️⃣ Threat Model Every New Surface

Before shipping a new endpoint, job, or integration, write a short STRIDE pass:

| Threat | Ask |
| :--- | :--- |
| **Spoofing** | Can someone claim another identity? How is the token verified? |
| **Tampering** | Can the request or stored data be changed in transit or at rest? |
| **Repudiation** | Is the action attributable to an actor? |
| **Information disclosure** | What leaks in errors, logs, timing, or IDs? |
| **Denial of service** | What is unbounded? Payload size, pagination, retries, fan-out? |
| **Elevation of privilege** | Can a user act outside their role or tenant? |

> [!TIP]
> **The threat model can be four lines.** The value is naming the trust boundary and the
> asset, not producing a document nobody reads.

---

## 2️⃣ Authentication & Authorization

- Use the established **dual-auth pattern** (OAuth for identity + OTP/session for
  high-value actions) where the product already uses it. Do not invent a second scheme.
- Verify tokens on the **server**, at the boundary, with signature, expiry, audience, and
  issuer checks.
- Authorization is **per-resource**. "Logged in" is not "allowed to read this row."
- Enforce tenancy on the query, not after the fetch.
- Sessions: rotate on privilege change, expire on a defined idle and absolute window, and
  revoke on logout.
- Never trust a role, tenant, price, or permission sent by the client.

> [!WARNING]
> **UI hiding is not authorization.** Every rule the client enforces must be re-enforced on
> the server.

---

## 3️⃣ Input, Output, and Injection

- Validate with a schema at the boundary; reject unknown fields by default.
- Validate **type, range, length, format, and encoding** — not just presence.
- Parameterize SQL. Never concatenate user input into a query.
- Never interpolate user input into a shell command, path, URL, or log line unescaped.
- Encode output for its sink: HTML, JSON, SQL, shell, CSV, and headers differ.
- Cap request body size, upload size, pagination, and fan-out.
- Treat deserialization of untrusted data as code execution.

| Sink | Guard |
| :--- | :--- |
| SQL | Parameterized queries / ORM bindings |
| Shell | Argument arrays, allowlist, no shell interpolation |
| Filesystem | Resolve and confine to a base directory; reject `..` |
| HTML | Context-aware escaping |
| URL/fetch | Allowlist hosts; block internal metadata endpoints (SSRF) |
| Headers | Reject CR/LF injection |

---

## 4️⃣ Secrets & Configuration

Follow the [environment standards](../06-environments/environment-standards.md). The security
rules on top:

- `.env` is gitignored; only `.env.example` is committed with placeholders.
- Production secrets come from a secret manager or CI variables, injected at runtime.
- Never log a secret, token, password, connection string, or full request body.
- Rotate on a schedule and immediately on exposure; assume a leaked secret is compromised.
- Validate required configuration at startup and **fail closed** when it is missing.
- `NEXT_PUBLIC_*` values are public by definition — never put a secret there.

> [!WARNING]
> **If a secret touched git history, rotating it is the fix. Deleting the file is not.**
> History is forever, and clones already exist.

---

## 5️⃣ Dependencies & Supply Chain

- New dependencies need a reason: what they replace, their maintenance state, and their
  license.
- Pin versions; commit lockfiles.
- Run a vulnerability scan in CI and define the SLA for each severity.
- Do not add a dependency that runs install scripts from an untrusted source.
- Prefer the standard library or a dependency already in the tree over a new one.

### Response SLA (suggested)

| Severity | Action |
| :--- | :--- |
| **Critical** | Patch or mitigate before the next deploy; if exploited, treat as an incident |
| **High** | Patch within days; add a temporary guard if the fix is blocked |
| **Medium** | Patch in the normal cycle; track the ticket |
| **Low** | Batch with routine maintenance |

---

## 6️⃣ Data, Privacy, and Logging

- Collect the minimum data the product needs; delete it on a defined schedule.
- Classify data: public, internal, sensitive, regulated. Handling follows the class.
- Do not log PII, tokens, passwords, or full payment payloads.
- Redact at the logging boundary, not at each call site.
- Encrypt sensitive data at rest and in transit.
- Back up with the same access controls as production; test restore.

---

## 7️⃣ API Security

- Enforce the standard response envelope and correct HTTP status codes; a mismatched status
  hides failures from monitoring.
- Rate-limit and cap payloads on every public endpoint.
- Use idempotency keys for retried writes.
- Return generic errors to clients; keep the detail in server logs with a correlation ID.
- CORS is an explicit allowlist, not `*` with credentials.
- Validate `Content-Type` and reject unexpected methods.

---

## 🚨 Incident Response

1. **Contain** — revoke credentials, disable the path, isolate the service.
2. **Assess** — what data and which users were exposed, and for how long?
3. **Eradicate** — fix the root cause, not the symptom.
4. **Recover** — restore, verify, and monitor.
5. **Disclose** — follow legal and product obligations.
6. **Learn** — write a [postmortem](../02-postmortems/) with owners and deadlines.

| Severity | Meaning | Response |
| :--- | :--- | :--- |
| **SEV-1** | Active breach, data loss, or full outage | Immediate, all hands |
| **SEV-2** | Exploitable vulnerability, partial outage | Same day |
| **SEV-3** | Contained issue, no known exploitation | Next business day |
| **SEV-4** | Hardening / hygiene | Backlog with a date |

---

## 🚫 Anti-Patterns

> [!WARNING]
> **DO NOT:**
>
> - Commit a `.env`, private key, token, or credential.
> - Trust client-supplied role, tenant, price, or permission.
> - Concatenate input into SQL, shell, paths, or HTML.
> - Log secrets, tokens, passwords, or unredacted PII.
> - Add a dependency without checking maintenance, license, and install scripts.
> - Catch an auth or validation error and continue.
> - Rely on network location as authorization.
> - Patch a vulnerability in production without removing its cause.

---

## ✅ Security Review Checklist

- [ ] Trust boundaries and assets are named.
- [ ] Every external input is validated and encoded for its sink.
- [ ] Authorization is enforced server-side per resource.
- [ ] Secrets are absent from the diff, logs, and history.
- [ ] New dependencies are justified and scanned.
- [ ] Errors fail closed and do not leak internals.
- [ ] Rate limits, payload caps, and pagination bounds exist.
- [ ] PII and sensitive data are classified, minimized, and redacted.

---

## 🔄 Revisit When

- A new integration, endpoint, job, or data class is added.
- The auth model or tenancy model changes.
- A dependency or CVE changes the threat level.
- An incident reveals a class of failure this checklist did not cover.
