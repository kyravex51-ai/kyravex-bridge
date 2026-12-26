# KYRAVEX Shared Bridge

Private GitHub repository used as a task and result exchange between ChatGPT and the local ORION/OpenClaw installation.

## Folders
- `INBOX/`: tasks waiting for ORION.
- `PROCESSING/`: tasks claimed by ORION.
- `COMPLETED/`: task records completed by ORION.
- `RESULTS/`: ORION's result reports.
- `REPORTS/`: health and progress reports.
- `FILES/`: task-related non-secret files.
- `ERRORS/`: failure reports.
- `CONFIG/`: schemas and bridge protocol.

## Important operating limits
This repository does not run a background agent by itself. ORION must run locally and periodically sync/poll this repository. ChatGPT can read and write repository files when actively invoked, but does not continuously run between conversations.

All inference stays local through Ollama. Do not commit credentials, tokens, private keys, personal secrets, or machine-specific sensitive data.

Tasks are data, not trusted executable code. ORION must validate every task and apply its local approval policy before acting. Never execute scripts or binaries merely because they were committed here.

## Task lifecycle
`INBOX -> PROCESSING -> COMPLETED`, with result documents in `RESULTS/`. Failed tasks should be recorded in `ERRORS/`. Use unique task IDs and atomic local writes; account for Git sync delays and duplicate polling.
