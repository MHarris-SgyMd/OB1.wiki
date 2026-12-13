# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`ec733eec02a6`](https://github.com/MHarris-SgyMd/OB1/commit/ec733eec02a61ab46b376c33a137f4d57c0ce9f4) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/49138083636) · 2026-12-13T17:15:55Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `db/test-board-findings.ts` | whole | 73 | 73 | 0 | 0 | replay-gate |
| `db/test-brain-compare.ts` | whole | 184 | 184 | 0 | 0 | replay-gate |
| `db/test-cli.ts` | whole | 581 | 581 | 0 | 0 | replay-gate |
| `db/test-connect.ts` | whole | 1047 | 1047 | 0 | 0 | replay-gate |
| `db/test-coordinator.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-engines.ts` | whole | 809 | 809 | 0 | 0 | replay-gate |
| `db/test-live.ts` | shard claims | 254 | 254 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 462 | 462 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 396 | 396 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1235 | 1235 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 204 | 204 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 244 | 244 | 0 | 0 | db-live |
| `db/test-parity-lanes.ts` | whole | 49 | 49 | 0 | 0 | replay-gate |
| `db/test-parity-lock.ts` | whole | 91 | 91 | 0 | 0 | replay-gate |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 4077 | 4077 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 4077 | 4077 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-slot-relay.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `db/test-upgrade.ts` | whole | 963 | 963 | 0 | 0 | data-layer |
| `db/test-weekly-digest.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-worker-bootstrap.ts` | whole | 189 | 189 | 0 | 0 | replay-gate |
| `deploy/federated/test-broker.ts` | whole | 388 | 388 | 0 | 0 | repo-consistency |
| `evals/board-replay.ts` | --self-check | 27 | 27 | 0 | 0 | portable-server |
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
| `mcp-server/test-mcp.ts` | whole | 436 | 436 | 0 | 0 | portable-server |
| `recipes/_shared/test-atomize-text.mjs` | whole | 67 | 67 | 0 | 0 | repo-consistency |
| `recipes/_shared/test-gmail.mjs` | whole | 75 | 75 | 0 | 0 | repo-consistency |
| `rest-client/test-client.ts` | whole | 234 | 234 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 117 | 117 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 240 | 240 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 789 | 789 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 167 | 167 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1424 | 1424 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 475 | 475 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 742 | 742 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 705 | 705 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 865 | 865 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 2045 | 2045 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 377 | 377 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 1090 | 1090 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 98 | 98 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
