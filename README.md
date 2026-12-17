# TruAgent Handbook

**TruAgent** is a platform for running controlled multi-agent experiments. [TruLab](https://github.com/truagent-world/TruLab) provides the execution kernel and command-line interface. This repository is the single source of truth for the **TruAgent Handbook**, rendered online at <https://truagent-world.github.io/handbook.html> and bundled offline inside the local TruLab web app.

**Ecosystem**: [TruLab](https://github.com/truagent-world/TruLab) (core kernel & CLI) · [Frontend](https://github.com/truagent-world/Frontend) (Web UI) · [Scenarios](https://github.com/truagent-world/Scenarios) (runnable scenario packages) · **Handbook** (this repo)

## Where to Start

- **New to TruAgent?** Start with the [Guide Overview](guide/README.md), install via [Environment Setup](guide/00-setup.md), then pick [Web Quickstart](guide/01-web-quickstart.md) or [CLI Quickstart](guide/01-quickstart.md).
- **Authoring or customizing a scenario?** Read [04 Scenario Protocol](concepts/04-scenario-protocol.md), try [Custom Code & Extensions](guide/02-custom-code.md), and keep [Scenario Contract](reference/scenario-contract.md) open as a lookup.
- **Curious how the platform works under the hood?** Read [Concepts 01–04](concepts/README.md) in order — each chapter takes a few minutes and includes an architecture diagram.

---

## Handbook Map

### [Guide](guide/README.md) — Practical Workflows

1. [Overview](guide/README.md) — Quick introduction and entry points.
2. [Environment Setup](guide/00-setup.md) — Prerequisites, first-time install, Raft, and launching the local server.
3. [Web Quickstart](guide/01-web-quickstart.md) — Run your first experiment in Quick Start, inspect results, compare Cases, and check token usage.
4. [CLI Quickstart](guide/01-quickstart.md) — Clone Cases, run controlled or batched experiments, and review artifacts from the terminal.
5. [Custom Code & Extensions](guide/02-custom-code.md) — Add L1 `OVERRIDES` or an L2 `WorldHandler` in Quick Start or the CLI.
6. [Environment & Troubleshooting](guide/03-troubleshooting.md) — Diagnose setup issues (`check_env.py`) and fix common errors.

### [Concepts](concepts/README.md) — How TruAgent Works

1. [01 Design Philosophy](concepts/01-design-philosophy.md) — Why multi-agent systems need a dedicated environment layer.
2. [02 Overall Architecture](concepts/02-overall-architecture.md) — How the Web UI, CLI, packages, kernel, and run artifacts fit together.
3. [03 Kernel Design](concepts/03-kernel-design.md) — Three primitives (`Agent`, `World`, `Task`), two pipes (`WorldGateway`, `Channel`), and convergence.
4. [04 Scenario Protocol](concepts/04-scenario-protocol.md) — How scenario packages compile deterministically into Core IR.

### [Scenarios](scenarios/README.md) — Built-in Environments

- [Scenarios Overview](scenarios/README.md) — Side-by-side comparison and real-world sampling notes.
- [openlibrary_sampled](scenarios/openlibrary_sampled.md) · [tau_retail_fulfillment](scenarios/tau_retail_fulfillment.md) · [science_virtual_lab](scenarios/science_virtual_lab.md) · [cooperbench](scenarios/cooperbench.md) · [scenario_template](scenarios/scenario_template.md)

### [Reference](reference/README.md) — Specs & Contracts

- [Scenario Contract](reference/scenario-contract.md) — Full `schema_version: "3.0"` syntax, expansion rules, and `WorldHandler` SDK.
- [Token Usage](reference/usage.md) — `runs/<run_id>/usage.json` schema, coverage rules, and custom runtime reporting.
- Module-local specs: [Web Backend API](https://github.com/truagent-world/Frontend/blob/main/builder/API.md) · [Trace Event Contract v1](https://github.com/truagent-world/Frontend/blob/main/viewer/docs/EVENTS.md)
