# Test counts

Each Brain Checks suite's assertion total on `main`, as the run of the last push to `main` counted it. Brain Checks writes this page (SMD-3614); an edit by hand is replaced at the next push.

Commit [`67fc2740c4d6`](https://github.com/MHarris-SgyMd/OB1/commit/67fc2740c4d6ac99234751307374853c2b2250e2) · [its run](https://github.com/MHarris-SgyMd/OB1/actions/runs/49895016058) · 2026-12-16T20:24:21Z

| Suite | Run | Assertions | Passed | Failed | Skipped | Job |
|---|---|---:|---:|---:|---:|---|
| `db/test-board-findings.ts` | whole | 74 | 74 | 0 | 0 | replay-gate |
| `db/test-brain-compare.ts` | whole | 184 | 184 | 0 | 0 | replay-gate |
| `db/test-cli.ts` | whole | 614 | 614 | 0 | 0 | replay-gate |
| `db/test-connect.ts` | whole | 1090 | 1090 | 0 | 0 | replay-gate |
| `db/test-coordinator.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-engines.ts` | whole | 934 | 934 | 0 | 0 | replay-gate |
| `db/test-parity-lanes.ts` | whole | 49 | 49 | 0 | 0 | replay-gate |
| `db/test-parity-lock.ts` | whole | 91 | 91 | 0 | 0 | replay-gate |
| `db/test-replay.ts` | whole | 2 | 2 | 0 | 0 | replay-gate |
| `db/test-schema.ts` | width 1024 | 4171 | 4171 | 0 | 0 | db-schema |
| `db/test-schema.ts` | width 768 | 4171 | 4171 | 0 | 0 | db-schema |
| `db/test-slot-relay.ts` | whole | 191 | 191 | 0 | 0 | replay-gate |
| `db/test-weekly-digest.ts` | whole | 71 | 71 | 0 | 0 | replay-gate |
| `db/test-worker-bootstrap.ts` | whole | 189 | 189 | 0 | 0 | replay-gate |
| `deploy/federated/test-broker.ts` | whole | 387 | 387 | 0 | 0 | repo-consistency |
| `evals/board-replay.ts` | --self-check | 28 | 28 | 0 | 0 | portable-server |
| `evals/eval-claim-validity.ts` | --self-check | 162 | 162 | 0 | 0 | portable-server |
| `evals/eval-inferred-priority.ts` | --self-check | 140 | 140 | 0 | 0 | portable-server |
| `evals/eval-priority-gates.ts` | --self-check | 43 | 43 | 0 | 0 | portable-server |
| `evals/eval-priority.ts` | --self-check | 94 | 94 | 0 | 0 | portable-server |
| `evals/eval-projection-replay.ts` | --self-check | 121 | 121 | 0 | 0 | portable-server |
| `evals/eval-write-path.ts` | --self-check | 150 | 150 | 0 | 0 | portable-server |
| `integrations/test-auth.ts` | whole | 67 | 67 | 0 | 0 | portable-server |
| `jev/test-jev.ts` | whole | 116 | 116 | 0 | 3 | portable-server |
| `mcp-server/test-mcp.ts` | whole | 440 | 440 | 0 | 0 | portable-server |
| `recipes/_shared/test-atomize-text.mjs` | whole | 67 | 67 | 0 | 0 | repo-consistency |
| `recipes/_shared/test-gmail.mjs` | whole | 75 | 75 | 0 | 0 | repo-consistency |
| `rest-client/test-client.ts` | whole | 248 | 248 | 0 | 0 | portable-server |
| `server-portable/test-auth.ts` | whole | 253 | 253 | 0 | 0 | portable-server |
| `server-portable/test-jobs.ts` | whole | 45 | 45 | 0 | 0 | portable-server |
| `server-portable/test-plugins.ts` | whole | 308 | 308 | 0 | 0 | portable-server |
| `server-portable/test-rest.ts` | whole | 932 | 932 | 0 | 0 | portable-server |
| `server-portable/test-server.ts` | whole | 2264 | 2264 | 0 | 0 | portable-server |
| `server-portable/test-thoughts.ts` | whole | 1110 | 1110 | 0 | 0 | portable-server |

A run's skipped cases could not run there (a group its Postgres lacks, say) and are not in its total.

Jobs that did not succeed, whose rows may be missing or partial: `db-live` (failure), `data-layer` (failure), `preflight-rest` (failure).
