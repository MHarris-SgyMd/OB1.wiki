# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`b6f975b62988`](https://github.com/MHarris-SgyMd/OB1/commit/b6f975b62988cdf1bc2dcbcf3eb86293df6574ab) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/42827696635) · 2026-11-10T13:55:12Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard extract | 361 | 361 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 359 | 359 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1373 | 1373 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 178 | 178 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 43 | 43 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3344 | 3344 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3344 | 3344 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 785 | 785 | 0 | 0 | data-layer |
| `evals/board-replay.ts` | --self-check | 27 | 27 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 93 | 93 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 155 | 155 | 0 | 0 | portable-server |
| `jev/test-jev.ts` | whole | 115 | 115 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 193 | 193 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 192 | 192 | 0 | 0 | portable-server |
| `server-portable/test-auth.ts` | whole | 209 | 209 | 0 | 0 | portable-server |
| `server-portable/test-e2e-sql.ts` | whole | 727 | 727 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 321 | 1 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1201 | 1201 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 291 | 291 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 401 | 401 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 670 | 670 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 481 | 481 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 669 | 669 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1549 | 1549 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 316 | 316 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 876 | 876 | 0 | 0 | portable-server |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Jobs that did not succeed, whose rows may be missing or partial: `data-layer` (failure).
