# PostgreSQL Slow Queries: A Reproducible Audit Walkthrough

**Technical note and fixed-scope B2B service** · Mhamed Askoure · Python / PostgreSQL · Morocco (remote / asynchronous)

> **Need help diagnosing slow PostgreSQL queries?** A written, fixed-scope audit is available for **USD $300**: up to **three** queries, a prioritized report within **48 hours after written scope and funding agreement and receipt of usable sanitized diagnostics**, and one email Q&A round. **[Request the audit by email](mailto:zongsm@gmail.com?subject=PostgreSQL%20Slow-Query%20Audit%20-%20%24300)** or contact **zongsm@gmail.com**.

## 48-hour service package — USD $300

**For data engineering teams, SaaS teams and PostgreSQL consultancies:** a remote, written diagnostic for up to three slow read-only SQL queries. The 48-hour delivery window begins only after written scope and funding agreement and receipt of usable sanitized SQL, schema/index metadata and execution plans.

**Practical example (illustrative, not measured):** a tenant-event ETL job retrieves the latest 50 pending events. If `EXPLAIN (ANALYZE, BUFFERS)` reveals a large scan and expensive sort, the audit evaluates the partial composite index on `(tenant_id, created_at DESC)` with `WHERE status = 'pending'`, shown below. The report specifies how to compare matched before/after execution plans, latency and buffers, plus write overhead and rollback. No percentage improvement is promised.

**Deliverable:** prioritized findings, SQL/index candidates, reproducible validation steps, risks and rollback notes, and one email Q&A round. No production credentials required. [Request a paid audit](mailto:zongsm@gmail.com?subject=PostgreSQL%2048-hour%20audit%20-%20USD%20300).

## The business problem

A SaaS API, BI dashboard, or ELT pipeline may slow down because of large scans, an unsuitable index, skewed tenant data, poor row-count estimates, sort pressure, or blocking. Selecting an index from the SQL text alone is not a reliable diagnosis. The relevant evidence is the actual execution plan **plus** the workload and table characteristics.

## Illustrative workload: latest unprocessed tenant events

This is an **illustration**, not a customer production benchmark. Suppose a multi-tenant application repeatedly runs:

```sql
SELECT id, tenant_id, event_type, payload, created_at
FROM event_telemetry
WHERE tenant_id = $1
  AND status = 'pending'
  AND created_at >= NOW() - INTERVAL '7 days'
ORDER BY created_at DESC
LIMIT 50;
```

One **candidate to test** for a workload dominated by the pending-event query is a partial composite index:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_telemetry_pending_tenant_created
ON event_telemetry (tenant_id, created_at DESC)
INCLUDE (id, event_type)
WHERE status = 'pending';
```

**Why that shape?** The tenant is an equality filter; the timestamp range and descending order can benefit from an ordered index; and a partial predicate may keep the index smaller if only a minority of rows are pending. The index is **not a universal fix**: low selectivity, high insert/update frequency, different parameter distributions, or query changes can make it ineffective. The returned `payload` may still require heap access, and indiscriminately including a large JSON payload could increase index size and write cost. `CREATE INDEX CONCURRENTLY` must run outside a transaction block and requires operational review.

## Evidence-based audit workflow

1. **Scope and anonymize.** Record PostgreSQL version, hosting, query purpose, schema and current indexes. Replace sensitive literals, credentials, customer data, and identifiers where needed.
2. **Establish a baseline.** Obtain `EXPLAIN (ANALYZE, BUFFERS)` for each approved **read-only SELECT** in a safe environment, with comparable parameters and data distributions. `ANALYZE` **actually executes the query**; use it only where authorized and safe. Capture elapsed time, returned rows, estimated versus actual rows, buffer reads/hits, scans and sorts, and whether there is lock contention.
3. **Form a hypothesis.** Compare sequential versus index scans, filter selectivity, joins, sort operations, misestimates, buffer pressure, and, where supported by evidence, blocking. Evaluate whether the proposed index would match the frequent query pattern.
4. **Validate changes.** Test a candidate index or SQL rewrite on an approved staging/representative workload. Compare before/after plans, latency distribution, buffers and write amplification; do not mix unmatched workloads or imply causal improvement from a single run.
5. **Plan rollback.** Document index maintenance costs, permissions and the cleanup path if a concurrent index build fails. Recommend production rollout only through the client's normal change controls.

## Fixed-price deliverables

| Item | What the buyer receives |
| --- | --- |
| Query scope | Review of up to **3 slow queries**, with supplied schema/index metadata and sanitized plans |
| Diagnostic note | Evidence-backed findings on execution plans, cardinality, I/O, indexing and relevant contention |
| Action plan | Prioritized SQL/index recommendations, commands to validate hypotheses, risks and rollback notes |
| Delivery | Written report within **48 hours** after written scope and funding agreement and receipt of required inputs |
| Follow-up | One asynchronous email Q&A round |
| Price | **USD $300**, with scope, acceptance criteria and payment arrangement agreed before work begins |

No production credentials are needed by email. Hands-on production changes, database access, and larger scopes are separate engagements.

## Evidence, provenance and limitations

- This repository contains a **technical design and sample SQL**, not independently verified client production performance results.
- **No measured percentage speedup or infrastructure saving is claimed**. Any quantitative result for a client requires comparable before/after plans and workload measurements.
- Relevant public engineering artifacts: [PostgreSQL Data Manager repository](https://github.com/zongsm-cmyk/kaggle_postgre_challenge) and [Kaggle PostgreSQL challenge write-up](https://www.kaggle.com/competitions/python-postgre-sql-data-pipeline-optimization-challenge/writeups/query-slayer-ordinal-folded-jsonb-expansion-for-p). These are portfolio references, **not proof of a particular customer's latency improvement**.

## Related API reliability boundary

Slow SQL and upstream API failures require different diagnostics. If the execution plan is acceptable but the application still stalls on LLM provider timeouts or HTTP 429 responses, inspect caller deadlines, retry limits and fallback behavior separately. The optional paid [LLM Reliability Rescue Kit — provider failover, circuit breaker and DLQ examples](https://mhamedasskoure.gumroad.com/l/lujvp?utm_source=github&utm_medium=postgresql_case_study&utm_campaign=api_retry_boundary_20261204) covers that Python/API failure boundary; it is not a PostgreSQL tuning tool or a prerequisite for this audit. Test any examples in a representative environment.

## Start a paid diagnostic

Email **[zongsm@gmail.com](mailto:zongsm@gmail.com?subject=PostgreSQL%20Slow-Query%20Audit%20-%20%24300)** with your PostgreSQL version, hosting context, affected workload, business impact, and whether the **$300 / 48-hour written-audit** scope fits your budget. If suitable, send up to three **sanitized** SQL queries, relevant indexes and safe `EXPLAIN (ANALYZE, BUFFERS)` output **after** we agree how to handle diagnostics.

**Next step:** We confirm scope, deliverables, acceptance criteria and funding in writing **before** analysis begins.
