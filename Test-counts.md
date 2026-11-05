# Test counts

Each Fork Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Fork Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`665347b33182`](https://github.com/MHarris-SgyMd/OB1/commit/665347b33182b132032a6981ef0b42818244038d) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/41960793064) · 2026-11-05T03:24:53Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard extract | 360 | 360 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 347 | 347 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1285 | 1285 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 178 | 178 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3196 | 3196 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3196 | 3196 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 753 | 753 | 0 | 0 | data-layer |
| `evals/eval-priority.ts` | --self-check | 79 | 79 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 4 | 4 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `extensions/test-auth.ts` | whole | 216 | 216 | 0 | 0 | portable-server |
| `extensions/test-writes.ts` | whole | 169 | 169 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 112 | 112 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 193 | 193 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 184 | 184 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 107 | 107 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 201 | 201 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 700 | 700 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 156 | 156 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 231 | 231 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 881 | 881 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 144 | 144 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 284 | 284 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 454 | 454 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 586 | 586 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 384 | 384 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 628 | 628 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1457 | 1457 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 306 | 306 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 845 | 845 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 83 | 83 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
