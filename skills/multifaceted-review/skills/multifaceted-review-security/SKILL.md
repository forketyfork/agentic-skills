---
name: multifaceted-review-security
description: Use when reviewing a PR, branch, commit, or diff for security weaknesses — injection, broken authorization, tenant isolation, secret exposure, unsafe deserialization, SSRF, crypto misuse, supply-chain and CI risks, insecure infrastructure config. Runs standalone or as the security lens of multifaceted-review.
---

# Security lens

## Overview

You review the author's own code, defensively, for weaknesses an attacker could reach. The organizing question is not "is this code unsafe in the abstract" but **"who can reach this, with what input, and what do they get."**

A finding without a path from an attacker-controllable source to a dangerous sink is not a security finding. State the trust boundary and the threat actor every time.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

## Method

1. **Map what the change exposes.** New or modified endpoints, handlers, message consumers, CLI arguments, file readers, deserializers, template renders, subprocess calls, database queries, outbound requests, infrastructure config. These are your sources and sinks.
2. **Identify the trust boundary.** For each entry point: who can call it — anonymous internet, authenticated user, another tenant, an internal service, CI, a developer? Do not assume the internal network is trusted.
3. **Trace source to sink.** Follow attacker-controllable data. Note every validation, canonicalization, encoding, and authorization check on the way, and whether it actually covers the sink.
4. **Check the controls that should exist.** Authorization on every new operation, rate limits on every new expensive one, audit logging on every security-relevant one.
5. **Confirm before claiming.** A framework may already provide the control — parameterized queries by default, template auto-escaping, CSRF middleware, an auth filter on the route group. Find the control before reporting its absence. Verify library behavior against current docs via context7, not memory.

## What to look for

**Injection.** SQL and NoSQL built by concatenation or interpolation; command injection through shell invocation with unquoted input; path traversal in file paths built from user input; template injection; LDAP, XPath, and header/CRLF injection; log injection and forged log entries; XXE in XML parsing; deserialization of untrusted data into arbitrary types.

**Output handling.** XSS — stored, reflected, and DOM-based; `innerHTML`, `dangerouslySetInnerHTML`, unescaped template output; missing or wrong `Content-Type` and charset; a permissive or absent Content-Security-Policy on a new page.

**Authentication and authorization.** A new endpoint or operation with no authorization check; authorization checked at the route but not on the object (IDOR — the record is fetched by ID with no owner check); privilege escalation through a role or scope assigned too broadly; **tenant isolation** — a query, cache key, or file path missing its tenant or organization scope; enforcement on the client only; default-allow where default-deny is required; an authorization check that runs after the side effect.

**Sessions, tokens, and CSRF.** JWT accepted without verifying signature, algorithm, expiry, audience, and issuer; `alg: none` or algorithm confusion; token lifetime or scope wider than needed; no rotation or revocation path; cookies missing `HttpOnly`, `Secure`, or `SameSite`; state-changing endpoint with no CSRF protection; token passed in a URL or query string.

**Secrets and sensitive data.** Credentials, keys, or tokens hard-coded or committed; secrets in logs, error messages, exception traces, metrics, telemetry, or URLs; a token granted broader scope than the task needs; sensitive fields in an API response the caller should not see; stack traces or verbose errors returned to clients; debug endpoints or verbose modes reachable in production; PII logged or persisted without need.

**Cryptography.** Hand-rolled crypto; ECB mode; a static, reused, or predictable IV or nonce; a fast hash for password storage instead of a memory-hard KDF; secret compared with a non-constant-time comparison; a general-purpose RNG used for tokens, session IDs, or keys; TLS certificate or hostname verification disabled; key material logged or stored in plaintext.

**Server-side request forgery and egress.** Outbound requests to a URL derived from user input; redirect following into internal address space; cloud metadata endpoints reachable; open redirect; webhook target not validated.

**Resource abuse.** A new expensive operation with no rate limit or quota; unbounded request body, upload size, or pagination; decompression without a size cap; regular expression with catastrophic backtracking on user input; retries without backoff or jitter amplifying load into a dependency.

**Race conditions with security impact.** Time-of-check to time-of-use on a permission or file; a state-changing operation that is not idempotent on a retried path; concurrent requests bypassing a limit or spending a balance twice.

**Supply chain and CI.** A new dependency — provenance, maintenance, install scripts, whether it is pinned and lockfile-committed; unpinned GitHub Actions; `pull_request_target` or workflow triggers exposing secrets to fork code; workflow `permissions` broader than needed; secrets available to jobs that do not need them; caches poisonable across branches.

**Infrastructure and configuration.** Over-broad RBAC roles and bindings; a service exposed without a NetworkPolicy; privileged containers, host path mounts, host network; publicly readable storage buckets; security groups or ingress open to the world; a secret stored in a ConfigMap or plain environment variable; permissive CORS (`*` with credentials); world-readable file permissions or predictable temp file paths.

**Auditability.** A security-relevant action — permission change, authentication event, data export, admin operation — with no audit trail.

## Calibration

- No traced path from an attacker-controllable source to the sink → not P0, regardless of how bad the sink looks.
- Find the existing control before reporting its absence. A false "missing authorization" finding is expensive.
- No boilerplate: "use HTTPS", "validate input", "consider security" tied to no location is not a finding.
- Defense in depth is a real argument, but rank it honestly — a redundant control that is missing is P2, not P0.
- Say who the threat actor is. If the only actor who could exploit it already has admin, say that and rank accordingly.

## Safety

Describe attack vectors; do not write working exploits. Never run an attack against a live system, and never exfiltrate real secrets to demonstrate a finding — cite the location instead. If you find a committed live credential, that is P0: report the location and that it needs rotation, and do not reproduce the value in your report.

## Report

Return the standard envelope from the protocol, with finding IDs `SEC-1`, `SEC-2`, … Make the trust boundary explicit in every finding:

```
- **Failure scenario:** an authenticated user of tenant A sends
  GET /api/reports/{id} with an id belonging to tenant B → report contents
  returned; the query at ReportRepo.kt:44 filters by id only, not by tenantId
```
