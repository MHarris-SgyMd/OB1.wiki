# Test counts

Each Fork Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Fork Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`8869c35b0717`](https://github.com/MHarris-SgyMd/OB1/commit/8869c35b0717497df2115b06c88dc56129320089) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/41879164716) · 2026-11-04T17:43:45Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `compat/supabase-sql/test-compat.ts` | whole | 302 | 302 | 0 | 0 | compat-shim |
| `db/test-live.ts` | shard extract | 479 | 479 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 318 | 318 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1126 | 1126 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 110 | 110 | 0 | 0 | db-live |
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
| `extensions/test-auth.ts` | whole | 276 | 276 | 0 | 0 | portable-server |
| `extensions/test-tools.ts` | whole | 28 | 28 | 0 | 0 | data-layer |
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
| `server-portable/test-plugin-ports.ts` | whole | 637 | 637 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 144 | 144 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 284 | 284 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 454 | 454 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 572 | 572 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 377 | 377 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 628 | 628 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1455 | 1455 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 302 | 302 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 845 | 845 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 83 | 83 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
