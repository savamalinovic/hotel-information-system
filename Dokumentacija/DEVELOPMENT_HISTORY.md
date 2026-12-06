# BlueStars development history

BlueStars grew out of the original team's fiscal-administration project. The current application focuses on hotel operations. The original design materials and implementation remain available in this directory and in Git history.

The early development milestones explain a few conventions still visible in the code:

- **A00–A02** established local PostgreSQL and a separate test database. Flyway V1 captures the inherited schema, which explains the `efikas` database defaults and schema name. Later migrations evolve it in place.
- **A03–A05** introduced server-side role checks, a shared JSON error format, and the executable OpenAPI contract under `/api/v1`.
- **B01** added hotel and user administration, worker specializations, and an opt-in bootstrap for the first manager on an empty database.

See the [main README](../README.md) for current setup and the [database notes](../Projektovanje/database/README.md) for the migration source.
