# Marc | Parallel coding agents

An experimental coding-agent harness for turning a planned change into several independent tasks, executing them in parallel, and reviewing the combined result.

## How it works

1. A job file describes the goal, constraints, tasks and files assigned to each worker.
2. The Node.js runner rejects overlapping file ownership and snapshots the assigned files.
3. Meta Muse workers implement their tasks through file and command tools. Each worker has an explicit file allowlist.
4. A separate stitcher reviews the results and can make integration corrections.
5. The runner writes a report, per-task logs and diffs, and a summary to `.marc/runs/`.

The file restrictions are application-level guardrails, not an operating-system sandbox. Run experiments in a dedicated checkout and review the resulting diff before committing.

## Repository guide

| Path | Purpose |
|---|---|
| [bin/](bin/) | Command-line entry point |
| [src/run.js](src/run.js) | Task validation, parallel scheduling and reporting |
| [src/worker.js](src/worker.js) | Worker/model interaction |
| [src/tools.js](src/tools.js) | Workspace file and command tools |
| [src/stitch.js](src/stitch.js) | Cross-file integration review |
| [apps/marc-muse/](apps/marc-muse/) | Python planner, HTTP service, action execution and session experiments |
| [apps/bee-island/](apps/bee-island/) | Experimental Android interface |

## Getting started

Install Node.js with ES module support and configure your own Meta Model API credentials through the `MODEL_API_KEY` environment variable. Do not commit API keys or generated run logs.

```bash
npm install
node bin/marc-workers.mjs --help
```

Use [the example job](.marc/job.example.json) as a schema reference, replacing its paths with files from your own dedicated test workspace. Save your job as `.marc/job.json`, then run:

```bash
node bin/marc-workers.mjs run
```

This is an experimental personal project rather than a packaged IDE. The earlier desktop-editor prototype is not the focus of the current implementation.
