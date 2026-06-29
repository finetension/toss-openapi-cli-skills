---
name: toss-invest
description: Use when a user asks an agent to perform Toss Invest tasks through tosscli, including setup checks, account or asset reads, market data queries, order previews, or order workflows.
---

# Toss Invest

Use `tosscli` as the executor.

If `tosscli` is not available on `PATH`, tell the user to install it before
continuing:

```sh
npm install -g toss-openapi-cli
```

After installation, verify `tosscli version`.

If you do not already know the installed `tosscli` command structure, inspect
the full command registry once:

```sh
tosscli help --all --json
```

If that command is unavailable, inspect `tosscli help` and
`tosscli invest --help`.

Do not repeat the full registry inspection within the same workflow unless the
installed CLI appears to have changed. For the selected command, inspect its
`--help` before using that command for the first time in the current workflow.

Use the selected command's help as the source of truth for arguments, flags,
constraints, preview behavior, and execution behavior.

Treat successful stdout as JSON.
