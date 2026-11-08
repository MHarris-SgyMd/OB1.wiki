# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`c95b4bb61f47`](https://github.com/MHarris-SgyMd/OB1/commit/c95b4bb61f478739074b7af4ff91a5f3876f1ca6) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/42515475887) · 2026-11-08T19:40:13Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard extract | 361 | 361 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 349 | 349 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1346 | 1346 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 178 | 178 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 43 | 43 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3302 | 3302 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3302 | 3302 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 770 | 770 | 0 | 0 | data-layer |
| `evals/eval-priority.ts` | --self-check | 79 | 79 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 4 | 4 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 155 | 155 | 0 | 0 | portable-server |
| `integrations/test-writes.ts` | whole | 113 | 113 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 112 | 112 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 193 | 193 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 188 | 188 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 107 | 107 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 205 | 205 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 718 | 718 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 156 | 156 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 307 | 307 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1169 | 1169 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 291 | 291 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 400 | 400 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 657 | 657 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 430 | 430 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 652 | 652 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1490 | 1490 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 313 | 313 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 848 | 848 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 83 | 83 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
