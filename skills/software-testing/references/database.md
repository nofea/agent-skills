# Database tests

## Check the target first

Before anything connects, find out where the connection settings point. Look at the host and the database name, without printing the password. Continue only if it's a local or disposable database made for tests. If you aren't sure, stop and ask.

Make the test setup refuse to run against anything else, for example unless the database name ends in `_test`.

## Use the real engine

Test with the same engine and major version as production, in a disposable container or a local instance. Testcontainers does this in many languages. SQLite standing in for PostgreSQL or MySQL hides differences in types, constraints, locking and SQL syntax. Use it only if production does.

Build the schema by running the project's real migrations, not from a separate copy.

## Keep tests apart

| Method | Use it when | Watch out for |
| --- | --- | --- |
| Roll back a transaction after each test | Most tests | The code under test commits by itself, or uses several connections |
| Empty the tables between tests | The code commits | It's slower, and parallel tests need separate databases |
| A new schema or database per worker | Tests run in parallel | Setup time. Copy a prepared template if the engine allows it |

Each test creates the rows it needs, through small builder functions with sensible defaults. Don't depend on a large shared seed file.

## What to test

- **Queries:** filters, joins, nulls, empty results, duplicates, sort order with ties, and page boundaries. Include rows that must **not** come back.
- **Constraints:** unique, foreign key, not null and check. Try to break each one and assert the specific error.
- **Transactions:** fail halfway through and check that nothing was saved.
- **Concurrency:** use two real connections to test lost updates, double booking and deadlock handling, at the isolation level that production uses.
- **Data types:** decimals for money, time zones, Unicode and collation, and maximum lengths.
- **Access rules:** a tenant or user can't read or change another's rows. Connect as the application's role, because an owner or superuser can bypass row-level security.
- **Injection:** hostile strings are stored and returned as plain data.
- **Query count:** loading a list doesn't run one query per row.

## Migrations

1. Start from the previous schema **with realistic data in it**. An empty database hides most migration bugs.
2. Migrate, then check the schema and the data: row counts, converted values, defaults and nulls.
3. If down migrations are supported, go down and up again, and check what data is lost.
4. Check that the final schema matches what the code or ORM models expect.
5. If the app is deployed without downtime, check that the previous version of the code still works on the new schema.
6. Look for long locks and full table rewrites on large tables. Measure on a realistic size if it matters.

## Query performance

Load a realistic amount of data, update the statistics, and read the query plan. Plans on tiny tables mean nothing. In PostgreSQL, `EXPLAIN ANALYZE` really runs the statement, so wrap writes in a transaction and roll it back. For targets and measuring, see [performance.md](performance.md).
