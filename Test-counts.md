# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`e21322937686`](https://github.com/MHarris-SgyMd/OB1/commit/e21322937686854ff2e00aeb4a56dc2de15e0ba7) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/50919655156) · 2026-12-21T23:10:01Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `db/test-board-findings.ts` | whole | 74 | 74 | 0 | 0 | replay-gate |
| `db/test-brain-compare.ts` | whole | 184 | 184 | 0 | 0 | replay-gate |
| `db/test-cli.ts` | whole | 621 | 621 | 0 | 0 | replay-gate |
| `db/test-connect.ts` | whole | 1103 | 1103 | 0 | 0 | replay-gate |
| `db/test-coordinator.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-engines.ts` | whole | 979 | 979 | 0 | 0 | replay-gate |
| `db/test-live.ts` | shard claims | 254 | 254 | 0 | 0 | db-live |
| `db/test-live.ts` | shard extract | 462 | 462 | 0 | 0 | db-live |
| `db/test-live.ts` | shard long | 396 | 396 | 0 | 0 | db-live |
| `db/test-live.ts` | shard rest | 1283 | 1283 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sleep | 216 | 216 | 0 | 0 | db-live |
| `db/test-live.ts` | shard sweep | 252 | 252 | 0 | 0 | db-live |
| `db/test-parity-lanes.ts` | whole | 49 | 49 | 0 | 0 | replay-gate |
| `db/test-parity-lock.ts` | whole | 91 | 91 | 0 | 0 | replay-gate |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 4371 | 4370 | 1 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 4371 | 4371 | 0 | 0 | db-schema |
| `db/test-search-path.ts` | whole | 35 | 35 | 0 | 0 | db-live |
| `db/test-slot-relay.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `db/test-upgrade.ts` | whole | 1018 | 1018 | 0 | 0 | data-layer |
| `db/test-weekly-digest.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-worker-bootstrap.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `deploy/federated/test-broker.ts` | whole | 387 | 387 | 0 | 0 | repo-consistency |
| `evals/board-replay.ts` | --self-check | 28 | 28 | 0 | 0 | portable-server |
| `evals/eval-claim-validity.ts` | --self-check | 162 | 162 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority-gates.ts` | --self-check | 43 | 43 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --fixture-check | 30 | 30 | 0 | 0 | data-layer |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --gate | 8 | 8 | 0 | 0 | data-layer |
| `evals/eval-write-path.ts` | --self-check | 172 | 172 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 67 | 67 | 0 | 0 | portable-server |
| `integrations/test-writes.ts` | whole | 18 | 18 | 0 | 0 | data-layer |
| `jev/test-jev.ts` | whole | 116 | 116 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 443 | 443 | 0 | 0 | portable-server |
| `recipes/_shared/test-atomize-text.mjs` | whole | 61 | 61 | 0 | 0 | repo-consistency |
| `recipes/_shared/test-gmail.mjs` | whole | 75 | 75 | 0 | 0 | repo-consistency |
| `rest-client/test-client.ts` | whole | 266 | 266 | 0 | 0 | portable-server |
| `server-portable/test-agents.ts` | whole | 125 | 125 | 0 | 0 | data-layer |
| `server-portable/test-audit.ts` | whole | 66 | 66 | 0 | 0 | data-layer |
| `server-portable/test-auth.ts` | whole | 291 | 291 | 0 | 0 | portable-server |
| `server-portable/test-chunk-context.ts` | whole | 21 | 21 | 0 | 0 | data-layer |
| `server-portable/test-chunking.ts` | whole | 43 | 43 | 0 | 0 | data-layer |
| `server-portable/test-e2e-sql.ts` | whole | 799 | 799 | 0 | 0 | data-layer |
| `server-portable/test-egress.ts` | whole | 167 | 167 | 0 | 0 | data-layer |
| `server-portable/test-embedding-dimensions.ts` | whole | 11 | 11 | 0 | 0 | data-layer |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-local-provider.ts` | whole | 322 | 322 | 0 | 0 | data-layer |
| `server-portable/test-plugin-ports.ts` | whole | 1459 | 1459 | 0 | 0 | data-layer |
| `server-portable/test-plugins-sql.ts` | whole | 146 | 146 | 0 | 0 | data-layer |
| `server-portable/test-plugins.ts` | whole | 313 | 313 | 0 | 0 | portable-server |
| `server-portable/test-preflight.ts` | shard first | 490 | 490 | 0 | 0 | data-layer |
| `server-portable/test-preflight.ts` | shard rest | 773 | 773 | 0 | 0 | preflight-rest |
| `server-portable/test-rest-sql.ts` | whole | 912 | 912 | 0 | 0 | data-layer |
| `server-portable/test-rest.ts` | whole | 1016 | 1016 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 2442 | 2442 | 0 | 0 | portable-server |
| `server-portable/test-store-sql.ts` | whole | 397 | 397 | 0 | 0 | data-layer |
| `server-portable/test-thoughts.ts` | whole | 1110 | 1110 | 0 | 0 | portable-server |
| `server-portable/test-update-delete.ts` | whole | 98 | 98 | 0 | 0 | data-layer |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Jobs that did not succeed, whose rows may be missing or partial: `db-schema` (failure).
