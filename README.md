# TruAgent Handbook

**Single source of truth for [TruAgent](https://github.com/truagent-world) documentation.**

Part of [TruAgent](https://github.com/truagent-world) · [Read Online](https://truagent-world.github.io/handbook.html) · [Website](https://truagent-world.github.io/)

Rendered online at <https://truagent-world.github.io/handbook.html> and bundled offline inside the local [TruLab](https://github.com/truagent-world/TruLab) web server. After editing Markdown or SVG files here, rebuild from the sibling [Frontend](https://github.com/truagent-world/Frontend) repository with `python3 builder/build-handbook.py`.

## Contents

### [Guide](guide/README.md) — Practical Workflows

- [Overview](guide/README.md) — Quick introduction and entry points.
- [Environment Setup](guide/00-setup.md) — Prerequisites, first-time install, Raft, and launching the local server.
- [Web Quickstart](guide/01-web-quickstart.md) — Run experiments in Quick Start, inspect results, compare Cases, and check token usage.
- [CLI Quickstart](guide/01-quickstart.md) — Clone Cases, run controlled or batched experiments, and review artifacts from the terminal.
- [Custom Code & Extensions](guide/02-custom-code.md) — Add L1 `OVERRIDES` or an L2 `WorldHandler` in Quick Start or the CLI.
- [Environment & Troubleshooting](guide/03-troubleshooting.md) — Diagnose setup issues (`check_env.py`) and fix common errors.

### [Concepts](concepts/README.md) — How TruAgent Works

- [01 Design Philosophy](concepts/01-design-philosophy.md) — Motivation and the three guiding principles (`Realism`, `Observability`, `Scalability`).
- [02 Overall Architecture](concepts/02-overall-architecture.md) — How the Web UI, CLI, packages, kernel, and Run artifacts connect.
- [03 Kernel Design](concepts/03-kernel-design.md) — Three primitives (`Agent`, `World`, `Task`), two pipes (`WorldGateway`, `Channel`), and convergence.
- [04 Scenario Protocol](concepts/04-scenario-protocol.md) — How scenario packages compile deterministically into Core IR.

### [Scenarios](scenarios/README.md) — Built-in Environments

- [Scenarios Overview](scenarios/README.md) — Side-by-side comparison and sampling notes.
- [openlibrary_sampled](scenarios/openlibrary_sampled.md) · [tau_retail_fulfillment](scenarios/tau_retail_fulfillment.md) · [science_virtual_lab](scenarios/science_virtual_lab.md) · [cooperbench](scenarios/cooperbench.md) · [scenario_template](scenarios/scenario_template.md)

### [Reference](reference/README.md) — Specs & Contracts

- [Scenario Contract](reference/scenario-contract.md) — Full `schema_version: "3.0"` syntax, expansion rules, and `WorldHandler` SDK.
- [Token Usage](reference/usage.md) — `runs/<run_id>/usage.json` schema, coverage rules, and custom runtime reporting.
- Module-local specs: [Web Backend API](https://github.com/truagent-world/Frontend/blob/main/builder/API.md) · [Trace Event Contract](https://github.com/truagent-world/Frontend/blob/main/viewer/docs/EVENTS.md)
