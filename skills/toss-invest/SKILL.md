---
name: toss-invest
description: Use when a user asks an agent to perform Toss Invest tasks through tosscli, including setup checks, account or asset reads, market data queries, order previews, or order workflows.
---

# Toss Invest

Use `tosscli` as the executor.

At the start of a workflow, inspect the installed CLI help:

```sh
tosscli help
tosscli invest --help
```

Infer commands from the installed help structure. For the selected command,
read `--help` only when flags, arguments, or risk are unclear.

Treat successful stdout as JSON. For risky actions, use `--dry-run` or an
equivalent preview before live execution.

