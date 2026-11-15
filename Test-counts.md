# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`2818d79db37e`](https://github.com/MHarris-SgyMd/OB1/commit/2818d79db37e506670569913dfa636191d2f12e5) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/43663397269) · 2026-11-15T01:40:37Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard extract | 384 | 384 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 369 | 369 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1419 | 1419 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 178 | 178 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 62 | 62 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3544 | 3544 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3544 | 3544 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 843 | 843 | 0 | 0 | data-layer |
| `evals/board-replay.ts` | --self-check | 27 | 27 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 4 | 4 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 148 | 148 | 0 | 0 | portable-server |
| `integrations/test-writes.ts` | whole | 76 | 76 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 115 | 115 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 195 | 195 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 212 | 212 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 107 | 107 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 214 | 214 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 762 | 762 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 164 | 164 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1345 | 1345 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 401 | 401 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 691 | 691 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 520 | 520 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 713 | 713 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1650 | 1650 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 316 | 316 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 946 | 946 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 83 | 83 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
