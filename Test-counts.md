# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`8f1471630b72`](https://github.com/MHarris-SgyMd/OB1/commit/8f1471630b72591cd6ea66c755f9227df39d08ac) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/49837024364) · 2026-12-16T15:54:36Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `db/test-board-findings.ts` | whole | 74 | 74 | 0 | 0 | replay-gate |
| `db/test-brain-compare.ts` | whole | 184 | 184 | 0 | 0 | replay-gate |
| `db/test-cli.ts` | whole | 609 | 609 | 0 | 0 | replay-gate |
| `db/test-connect.ts` | whole | 1074 | 1074 | 0 | 0 | replay-gate |
| `db/test-coordinator.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-engines.ts` | whole | 876 | 876 | 0 | 0 | replay-gate |
| `db/test-live.ts` | shard claims | 254 | 254 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 462 | 462 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 396 | 396 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1248 | 1248 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 216 | 216 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 244 | 244 | 0 | 0 | db-live |
| `db/test-parity-lanes.ts` | whole | 49 | 49 | 0 | 0 | replay-gate |
| `db/test-parity-lock.ts` | whole | 91 | 91 | 0 | 0 | replay-gate |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 4171 | 4171 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 4171 | 4171 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-slot-relay.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `db/test-upgrade.ts` | whole | 987 | 987 | 0 | 0 | data-layer |
| `db/test-weekly-digest.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-worker-bootstrap.ts` | whole | 189 | 189 | 0 | 0 | replay-gate |
| `deploy/federated/test-broker.ts` | whole | 387 | 387 | 0 | 0 | repo-consistency |
| `evals/board-replay.ts` | --self-check | 28 | 28 | 0 | 0 | portable-server |
| `evals/eval-claim-validity.ts` | --self-check | 162 | 162 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority-gates.ts` | --self-check | 43 | 43 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 4 | 4 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 67 | 67 | 0 | 0 | portable-server |
| `integrations/test-writes.ts` | whole | 18 | 18 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 116 | 116 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 440 | 440 | 0 | 0 | portable-server |
| `recipes/_shared/test-atomize-text.mjs` | whole | 67 | 67 | 0 | 0 | repo-consistency |
| `recipes/_shared/test-gmail.mjs` | whole | 75 | 75 | 0 | 0 | repo-consistency |
| `rest-client/test-client.ts` | whole | 246 | 246 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 117 | 117 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 251 | 251 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 797 | 797 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 167 | 167 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1455 | 1455 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 486 | 486 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 750 | 750 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 792 | 792 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 923 | 923 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 2253 | 2253 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 396 | 396 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 1110 | 1110 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 98 | 98 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
