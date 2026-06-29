---
name: toss-invest
description: Use when a user asks an agent to perform Toss Invest tasks through tosscli, including setup checks, account or asset reads, market data queries, order previews, or order workflows.
---

# Toss Invest

Use `tosscli` as the executor.

At the start of a workflow, inspect the installed CLI help:

```sh
tosscli help --all --json
```

If that command is unavailable, inspect `tosscli help` and
`tosscli invest --help`.

Infer commands from the installed help metadata. For the selected command,
inspect its `--help` before using that command for the first time in the current
workflow.

Use the selected command's help as the source of truth for arguments, flags,
constraints, preview behavior, and execution behavior.

Treat successful stdout as JSON.
