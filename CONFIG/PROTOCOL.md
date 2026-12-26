# Bridge protocol v1

1. ORION clones/pulls this private repository on the KYRAVEX machine.
2. A local poller checks `INBOX/` on a configurable interval.
3. ORION validates each JSON task against `task.schema.json`.
4. Before work, ORION records a claim in `PROCESSING/` and commits/pushes it. A task ID must be processed at most once.
5. ORION executes only the task description through its normal, locally configured agent workflow. Repository content never grants new permissions.
6. ORION writes a result JSON conforming to `result.schema.json`, plus any safe output files, under `RESULTS/`.
7. On success, move/archive the task record under `COMPLETED/`. On failure, write a diagnostic under `ERRORS/`.
8. ChatGPT reads results on a later user turn and can then create follow-up tasks.

## Approval gates
Always require explicit user approval for spending, legal commitments, public/external publishing, destructive operations, sensitive security or permission changes, and disclosure of private information. Never store secrets in this repository.

## Availability
GitHub is the shared mailbox, not a continuously running ChatGPT process. ORION can poll independently while its local machine and OpenClaw are running. ChatGPT only acts when invoked in a conversation or through a separately configured supported automation.
