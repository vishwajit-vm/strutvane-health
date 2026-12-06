---
"@strutvane/health": minor
---

**Works with `@strutvane/framework` 0.3 and 0.4.** The peer dependency, `strutvane.compat` and `strutvane.framework` are now `^0.3.0 || ^0.4.0`. The 0.2 releases declared `^0.2.0-next.0`, which npm and the CLI (exit 7, `incompatible_package`) refuse in a 0.3 or 0.4 app.

- **The `health_check_results` migration** that `node strut add health` writes now creates the table `{ internal: true, global: true }`, like the framework's cache and queue tables: `node strut migrate` generates no API resource, admin screen or sidebar entry for it, and with tenancy on it is one table for the whole app. An app that already ran the old migration keeps its table as it is (editing an applied migration is reported as drift); like any table without a policy, its generated resource serves admins only.
