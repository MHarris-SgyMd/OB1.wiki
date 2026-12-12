# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`99f17a49cdaa`](https://github.com/MHarris-SgyMd/OB1/commit/99f17a49cdaa86372191d3ee3838cea2a8a90522) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/48981568748) · 2026-12-12T13:56:12Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `db/test-board-findings.ts` | whole | 73 | 73 | 0 | 0 | replay-gate |
| `db/test-brain-compare.ts` | whole | 184 | 184 | 0 | 0 | replay-gate |
| `db/test-cli.ts` | whole | 580 | 580 | 0 | 0 | replay-gate |
| `db/test-connect.ts` | whole | 1047 | 1047 | 0 | 0 | replay-gate |
| `db/test-coordinator.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-engines.ts` | whole | 748 | 748 | 0 | 0 | replay-gate |
| `db/test-live.ts` | shard claims | 254 | 254 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 446 | 446 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 338 | 338 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1390 | 1390 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 204 | 204 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 154 | 154 | 0 | 0 | db-live |
| `db/test-parity-lanes.ts` | whole | 43 | 43 | 0 | 0 | replay-gate |
| `db/test-parity-lock.ts` | whole | 91 | 91 | 0 | 0 | replay-gate |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 3948 | 3948 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 3948 | 3948 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-slot-relay.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `db/test-upgrade.ts` | whole | 948 | 948 | 0 | 0 | data-layer |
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
| `rest-client/test-client.ts` | whole | 230 | 230 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 117 | 117 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 236 | 236 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 761 | 761 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 167 | 167 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1424 | 1424 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 470 | 470 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 740 | 740 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 647 | 647 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 848 | 848 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 1915 | 1915 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 357 | 357 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 1090 | 1090 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 98 | 98 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Every job that runs suites succeeded.
