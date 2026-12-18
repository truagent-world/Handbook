# TruAgent Handbook

> Two agents update the same record. Could one overwrite the other’s work?

In Open Library, one agent corrects a book’s publication year while another moves the edition to a different page. TruAgent puts multi-agent teams inside a controlled, repeatable world so you can change one variable at a time and check whether the corrected year survives the move.

## Start Here

- **[Explore recorded case studies](https://truagent-world.github.io/TruLab.html#exploration)** — Browse seven real Open Library experiments with interactive replays and recorded traces. No API key or local install required.
- **[Try the classic simulated trace](https://truagent-world.github.io/case.html?id=concurrent-edits#case-trace)** — Select the red marker at **37s** on the Librarian row and compare it with the green marker at **51s**.
- **[Set up & run it yourself](00-setup.md)** — Install TruLab locally, launch a web session or run from the CLI, and supply your own model API key.
- **[Check token usage](01-web-quickstart.md#token-usage)** — Inspect how many tokens each agent, model, and task used in `usage.json` or **Run History**.

## Guides

| Guide | What You'll Learn |
| --- | --- |
| [Environment Setup](00-setup.md) | Prerequisites, first-time install, Raft, and starting a local `trulab.web` session |
| [Web Quickstart](01-web-quickstart.md) | Run an experiment visually in Quick Start, inspect Chat/Trace/Files, and compare Cases |
| [CLI Quickstart](01-quickstart.md) | Clone Cases, run non-interactive, interactive, or parallel batch experiments with `trulab` |
| [Custom Code & Extensions](02-custom-code.md) | Extend scenarios with L1 `OVERRIDES` or an L2 Python `WorldHandler` |
| [Environment & Troubleshooting](03-troubleshooting.md) | Run diagnostics with `check_env.py` and fix common setup or runtime issues |

## Keep Exploring

- Understand the ideas behind TruAgent → [Concepts](../concepts/01-design-and-architecture.md)
- Browse built-in environments → [Scenarios](../scenarios/README.md)
- Look up schema fields or `usage.json` → [Reference](../reference/README.md)

---

[Back to Handbook Index](../README.md)
