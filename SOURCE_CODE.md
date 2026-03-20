# Source Code Overview — cheap-ts (TypeScript Port)

All packages live under `packages/`. **Status: scaffolding complete; business logic not yet implemented.**

| Directory | Contents |
|-----------|----------|
| `packages/cheap-core/` | Core CHEAP type definitions (enums, interfaces) and stub implementation classes — built and compiled. |
| `packages/cheap-json/` | JSON serialization layer — scaffolded with stubs, not yet implemented. |
| `packages/cheap-db-sqlite/` | SQLite persistence (better-sqlite3) — scaffolded; requires C++ build tools on Windows. |
| `packages/cheap-db-postgres/` | PostgreSQL persistence (pg) — scaffolded with stubs. |
| `packages/cheap-db-mariadb/` | MariaDB/MySQL persistence (mariadb) — scaffolded with stubs. |

All stub implementations throw `"Not implemented"`. Next phase: port business logic from the Java implementation.

See `INITIAL_PLAN.md` for the full porting plan.
