# @strutvane/health

## 0.2.5

### Patch Changes

- 3ec51e8: The npm package now includes CHANGELOG.md, so the upgrade steps for each version can be read in `node_modules` and on npmjs.com (strutvane-tooling#25).

## 0.2.4

### Patch Changes

- c993e71: Accepts @strutvane/framework 0.8: the peer range and `strutvane.compat` add `^0.8.0` (now `^0.3.0 || ^0.4.0 || ^0.5.0 || ^0.6.0 || ^0.7.0 || ^0.8.0`), so the package installs next to framework 0.8.0 and the 0.8 CLI loads it. The lower bound is unchanged.

## 0.2.3

### Patch Changes

- 5e341cb: Accepts @strutvane/framework 0.7: the peer range and `strutvane.compat` become `^0.3.0 || ^0.4.0 || ^0.5.0 || ^0.6.0 || ^0.7.0`, so the package installs next to framework 0.7.0 and the 0.7 CLI loads it. The lower bound is unchanged.

## 0.2.2

### Patch Changes

- 2c9bc75: Accepts `@strutvane/framework` 0.6. The peer range and `strutvane.compat` are now `^0.3.0 || ^0.4.0 || ^0.5.0 || ^0.6.0`, so the package installs next to framework 0.6 and the 0.6 CLI loads it (the CLI refuses a package whose compat range does not accept its version). No code change: framework 0.5 keeps working as before.

## 0.2.1

### Patch Changes

- Works with `@strutvane/framework` 0.5: the peer dependency and `strutvane.compat` now accept `^0.5.0` as well, so the 0.5 CLI installs the package (`node strut add health`, or `npm install @strutvane/health` then `node strut install:health`). The tests now run against framework 0.5.0. No code changes.

## 0.2.0

### Minor Changes

- e5ea11c: **Works with `@strutvane/framework` 0.3 and 0.4.** The peer dependency, `strutvane.compat` and `strutvane.framework` are now `^0.3.0 || ^0.4.0`. The 0.2 releases declared `^0.2.0-next.0`, which npm and the CLI (exit 7, `incompatible_package`) refuse in a 0.3 or 0.4 app.
  
  - **The `health_check_results` migration** that `node strut add health` writes now creates the table `{ internal: true, global: true }`, like the framework's cache and queue tables: `node strut migrate` generates no API resource, admin screen or sidebar entry for it, and with tenancy on it is one table for the whole app. An app that already ran the old migration keeps its table as it is (editing an applied migration is reported as drift); like any table without a policy, its generated resource serves admins only.
- e4ed1f4: First release of `@strutvane/health`: application health checks (database reachability and
  latency, pending migrations, cache read/write, disk free space, storage writable, app key, debug
  mode in production, environment completeness, heartbeats for the queue and scheduler), results
  history in a migration-created table, ok/warning/failed thresholds, rate-limited notifications
  (Slack and webhooks through the framework's SSRF-safe HTTP client, mail through a port),
  `node strut health:check` and `health:list` with CI-friendly exit codes, a token- or
  policy-protected `GET /health.json` (never public by default; `/up` stays the public liveness
  probe), a custom checks API, and `node strut add health` installer.

### Patch Changes

- eb104e4: `GET /health.json` checks the credential first: a valid token, or a policy that allows the request, is always served. Only refused requests are counted, per client (an IPv4 address, or an IPv6 /64, with IPv4-mapped IPv6 counted as its IPv4 client), and after `max_failed_attempts` in a minute further refusals answer `429` instead of `401`.
  
  Check output masks more: the percent-encoded, JSON-escaped, base64 and base64url forms of known secret values; URL credentials up to the last `@` before the host; whole quoted values (with escapes) for keys such as `pass`, `auth`, `sig`/`signature`, `credential`, `cookie` and `session`; `Authorization`/`Cookie` header lines; Redis `AUTH` arguments; and Digest `response="…"`. Masking stays linear on long input.

## 0.2.0-next.1

### Patch Changes

- eb104e4: `GET /health.json` checks the credential first: a valid token, or a policy that allows the request, is always served. Only refused requests are counted, per client (an IPv4 address, or an IPv6 /64, with IPv4-mapped IPv6 counted as its IPv4 client), and after `max_failed_attempts` in a minute further refusals answer `429` instead of `401`.
  
  Check output masks more: the percent-encoded, JSON-escaped, base64 and base64url forms of known secret values; URL credentials up to the last `@` before the host; whole quoted values (with escapes) for keys such as `pass`, `auth`, `sig`/`signature`, `credential`, `cookie` and `session`; `Authorization`/`Cookie` header lines; Redis `AUTH` arguments; and Digest `response="…"`. Masking stays linear on long input.

## 0.2.0-next.0

### Minor Changes

- e4ed1f4: First release of `@strutvane/health`: application health checks (database reachability and
  latency, pending migrations, cache read/write, disk free space, storage writable, app key, debug
  mode in production, environment completeness, heartbeats for the queue and scheduler), results
  history in a migration-created table, ok/warning/failed thresholds, rate-limited notifications
  (Slack and webhooks through the framework's SSRF-safe HTTP client, mail through a port),
  `node strut health:check` and `health:list` with CI-friendly exit codes, a token- or
  policy-protected `GET /health.json` (never public by default; `/up` stays the public liveness
  probe), a custom checks API, and `node strut add health` installer.
