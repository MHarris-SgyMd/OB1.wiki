# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`1eb5a037592b`](https://github.com/MHarris-SgyMd/OB1/commit/1eb5a037592b1709d2e618090b7cc73377680206) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/44843698410) · 2026-11-21T00:35:09Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard claims | 242 | 242 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 384 | 384 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 338 | 338 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1242 | 1242 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 199 | 199 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 101 | 101 | 0 | 0 | db-live |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3685 | 3685 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3685 | 3685 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-upgrade.ts` | whole | 871 | 871 | 0 | 0 | data-layer |
| `evals/board-replay.ts` | --self-check | 27 | 27 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 148 | 148 | 0 | 0 | portable-server |
| `jev/test-jev.ts` | whole | 115 | 115 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 297 | 297 | 0 | 0 | portable-server |
| `rest-client/test-client.ts` | whole | 220 | 220 | 0 | 0 | portable-server |
| `server-portable/test-auth.ts` | whole | 216 | 216 | 0 | 0 | portable-server |
| `server-portable/test-e2e-sql.ts` | whole | 762 | 762 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 407 | 407 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 711 | 711 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 556 | 555 | 1 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 744 | 744 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1789 | 1789 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 316 | 316 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 960 | 960 | 0 | 0 | portable-server |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Jobs that did not succeed, whose rows may be missing or partial: `data-layer` (failure).
