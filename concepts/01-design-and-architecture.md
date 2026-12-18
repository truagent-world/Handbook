# 01 Design & Architecture

> How far an agent can go depends on the world it is placed in.

A single agent can reason sharply and still break things when it joins a team. Two well-meaning agents can each make sensible local calls and still overwrite each other's work — simply because they read different versions of the same record. **TruAgent moves those real-world collaboration pressures directly into the experiment environment**: role boundaries, private vs. public information, shared mutable state, cross-system dependencies, and events that unfold over time.

## Environment as a Service

**TruAgent gives each trial its own copy of a working environment.** The name is inspired by *The Truman Show*: Truman lives in a world that feels real, yet exists entirely within a controlled studio. Similarly, TruAgent places agents inside an isolated, interactive environment where their actions carry real consequences without touching real-world systems.

![Environment as a Service](../assets/environment-as-a-service.svg)

To make controlled experiments clean and repeatable, TruAgent decouples each trial along three independent dimensions:

| Layer | What It Owns |
| --- | --- |
| **Environment in the World** | Shared records, services, permissions, and events |
| **Agent** | Model, tools, and instructions for each agent |
| **Task** | Goal, workflow, and checks on the final state |

Reset the environment, **change one condition**, and compare the outcomes.

## Three Guiding Principles

TruAgent treats the environment as standalone infrastructure — decoupled from models, harnesses, and orchestration libraries:

- **Realism**: *Shared mutable records and real consequences beyond toy tasks.* Actions carry real effects and respond to new agent moves inside an isolated sandbox — when a support agent refunds an order, every other agent querying that order sees the updated state immediately, with realistic permissions, locking, outages, and timed events.
- **Observability**: *Full traces of every task — beyond pass or fail.* Identical scenario packages compile to the same initial Core IR, while the control plane and `WorldGateway` independently record every arrival, task transition, message, tool call, conflict, write, and token count in aligned timelines. You can trace who read or wrote what, which writes were rejected, where queue wait separated from actual work, and where cost went.
- **Scalability**: *Run many cases and repeated trials in parallel on lightweight copies.* Each Run spins up its own lightweight, disposable copy of the working environment from the same reusable kernel — making it practical to run A/B Cases, repeated trials, and parallel batches (`trulab batch`) across domains (declarative L1 rules in `scenario.json` plus optional L2 Python `WorldHandler`) and agent runtimes.

## Overall Architecture

To put these principles into practice across both visual and scripted workflows, TruAgent is organized into four layers connected by a shared **Scenario package** format, a deterministic **Core IR**, and self-contained **Run artifacts**. Both the Web UI and the CLI run experiments through the same **TruLab kernel**.

![TruLab Overall Architecture](../assets/platform-overall-architecture.svg)

### The Four Layers

#### 1. Interactive Layer (`frontend/`) & CLI

- **Web UI**: The homepage showcases interactive demos in **Exploration** and **Trace**. **Quick Start** guides you through five steps (**Scenario → Agents → World → Tasks → Run**) centered on the three core primitives, while optional panels (Groups, Channels, Timed Events, Database Rules) stay tucked away until you need them. You can also upload a single **Custom Code** (`.py`) file — parsed statically without executing user Python. Once a Run starts, follow live discussions in **Chat**, inspect tool calls in **Trace**, and browse past runs in **Run History**.
- **`trulab` CLI**: Handles validation, Scenario/Case management, live runs, parallel batches, and offline reports directly from the terminal.

#### 2. Scenario Assets (`scenarios/`)

Each **Scenario** is a self-contained folder: `scenario.json` declares the rules, `world/` holds seed databases, files, and workspaces, `events/` stores timed/conditional payloads, and `world/handler.py` adds optional L2 Python logic.

Saved **Cases** live under `scenarios/<scenario>/cases/<case>/`. Each Case is a complete, independent copy that goes through the exact same validation and execution pipeline as its parent.

#### 3. TruLab Kernel (`trulab/`)

The loader compiles each package into **Core IR** and runs static consistency checks. At runtime, the **Control Plane** schedules agents, advances tasks and events, and coordinates channels over Raft. Each agent runs inside an isolated OS sandbox and touches controlled resources exclusively through `WorldGateway`.

#### 4. Run Artifacts (`runs/`)

Every Run writes its logs, merged trace, world snapshot, and summary into `runs/<run_id>/`. Exported `artifacts/chat.html` and `artifacts/trace.html` open standalone offline, and `usage.json` tracks [token usage](../reference/usage.md).

### Shared Contracts Across Layers

| Contract | What It Carries | Why It Matters |
| --- | --- | --- |
| **Scenario Package** | `scenario.json` + `world/` + `events/` + optional `world/handler.py` | One portable format shared by Web UI, CLI, and kernel |
| **Unified Entrypoints** | Local HTTP API & `trulab` CLI | Zero drift between visual authoring and scripted experiments |
| **Core IR** | Deterministically expanded kernel config | Resolves shorthands and catches cross-plane issues before running |
| **Run Bundle** | Events, merged trace, report, `usage.json`, standalone HTML | Easy to archive, share, and inspect offline with no server running |

---

[Concepts Index](README.md) · [Next · 02 Kernel Design](02-kernel-design.md)
