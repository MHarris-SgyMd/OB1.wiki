# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`309c6acd53c7`](https://github.com/MHarris-SgyMd/OB1/commit/309c6acd53c76ed4f2e67c9da5577500c9a1d41d) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/46423489153) · 2026-11-30T13:06:02Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard claims | 255 | 255 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 386 | 386 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 338 | 338 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1374 | 1374 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 204 | 204 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 101 | 101 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3865 | 3865 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3865 | 3865 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 926 | 926 | 0 | 0 | data-layer |
| `evals/board-replay.ts` | --self-check | 27 | 27 | 0 | 0 | portable-server |
| `evals/eval-claim-validity.ts` | --self-check | 162 | 162 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority-gates.ts` | --self-check | 43 | 43 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 4 | 4 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 148 | 148 | 0 | 0 | portable-server |
| `integrations/test-writes.ts` | whole | 76 | 76 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 115 | 115 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 329 | 329 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 224 | 224 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 117 | 117 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 218 | 218 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 762 | 762 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 167 | 167 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1357 | 1357 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 445 | 445 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 718 | 718 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 580 | 580 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 813 | 813 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1828 | 1828 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 316 | 316 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 1072 | 1072 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 98 | 98 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
