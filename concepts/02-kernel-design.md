# 02 Kernel Design

Zooming into the TruLab kernel: it mediates between 1 to N sandboxed agents and a shared World — enforcing scenario rules, scheduling agent turns cleanly, and recording aligned traces of everything that happens.

## Kernel Overview

TruLab separates **resource access** from **workflow coordination** across **three orthogonal primitives** (`Agent`, `World`, `Task`) wired by **two pipes** (`WorldGateway`, `Channel`). Because they stay independent, you can change roles, world policies, or task workflows without tangling them up.

![Inside the TruLab Kernel: Primitives and Mediation](../assets/kernel-objects-and-context.svg)

| Primitive | Role |
| --- | --- |
| `Agent` | One of 1 to N named actors running inside isolated OS sandboxes with no direct World access (peers are part of the scenario). `Group` is an optional tag for sharing permissions and selectors. |
| `World` | The shared, controlled environment: files, databases, workspaces, read-only mounts, and an optional Python handler. |
| `Task` | An independent unit of work managed by an extensible state machine, assignment rules, and a shared board. Custom states map onto three kernel phases: `unassigned`, `active`, and `terminal`. |

- **`WorldGateway` (`Agent ↔ World`)**: Single boundary for all World I/O. Exposes only the tools an actor is allowed to call, enforces RBAC, concurrency locks, and guards/invariants, and records every call, conflict, and write.
- **`Channel` (`Agent ↔ Agent`)**: Carries peer collaboration and handoffs with isolated per-`(Agent, Channel)` sessions. A **Task Channel** opens automatically when a task first enters `active`; **Collaboration Channels** are declared, auto-derived (`#general`), or opened ad hoc under policy.

## WorldGateway & World Extensions

Zooming into the left pillar above: every read, write, and guard check targeting shared world state passes through `WorldGateway`. It keeps the kernel decoupled from domain logic by pairing a uniform four-step enforcement path with two tiers of world extensions.

![Zoom-In: WorldGateway and Two-Tier World Extensions](../assets/world-gateway-and-semantics.svg)

- **Two entrypoints**: Agents call `call()` (and `help` to inspect authorized tools); the Control Plane calls `check()` for silent boolean transition and event guards (and invokes scheduled event calls).
- **Four-step enforcement**:
  1. **Resolve & scope** — Match the operation to its provider and enforce per-actor and group RBAC so each actor sees and invokes only authorized tools.
  2. **Concurrency & locks** — Serialize guarded providers and apply `none` (last-writer-wins) or `optimistic` revision checks on writes.
  3. **Guards & invariants** — Execute the provider and verify `@guard` preconditions and `@invariant` checks before committing changes.
  4. **Audit & conflict log** — Record every read, write, `CONFLICT`, and touched `target_keys` in the Run's audit trace.

| World Resource | What It Gives Agents |
| --- | --- |
| Controlled Files (`world.files`) | `file.*` tools over public guidelines, private notes, and dynamic delivery collections (text or binary). Locking defaults to `none`. |
| Structured Database (`world.database`) | `db.*` tools with table/row/column RBAC and field constraints. Supports `none` (last-writer-wins) or `optimistic` revision locking. |
| Controlled Workspaces (`world.workspaces`) | `readonly`, `shared` (turn-boundary filesystem diff audit), `isolated` (per-agent copy), or `git` (canonical bare repo + `ws.*` sync/merge). |
| Read-Only Mounts (`world.mounts`) | Scoped read-only Web fetches and read-only MCP tools behind domain/tool allowlists. |

- **L1 declarative rules** live in `scenario.json` (resources, RBAC, locking).
- **L2 domain handlers** (`WorldHandler` in `world/handler.py`) are optional Python classes with `@action`, `@query`, `@guard`, and `@invariant` using `self.tx`, `self.files`, and read-only `self.workspaces`. Handlers only know about actors and world state — never channels, tasks, or scheduling.

### What the Platform Provides to Agents

Platform-generated sections stay cleanly separated from scenario author prompts, and channel messages preserve sender names and sequence numbers:

| Section | What's Inside | Source |
| --- | --- | --- |
| Environment facts | Actor identity, channel members, wake reason, bound task, visible resources, mounted paths, unpublished drafts | [Turn assembly](https://github.com/truagent-world/TruLab/blob/main/trulab/engine/prompt.py) & per-provider `prompt_summary(actor)` |
| Interface protocol | Tool signatures, response formats, retry rules, and reply conventions for the current turn | [Agent interface spec](https://github.com/truagent-world/TruLab/blob/main/trulab/protocol/agent_interface.py), verified by [prompt tests](https://github.com/truagent-world/TruLab/blob/main/tests/test_prompts.py) |

- **Task transitions**: Prompt assembly lists transitions matching the current state and actor role (without executing world guards); real authorization and guard checks run when tools execute.
- **Posting rules**: Claim turns expose only `list`, `task-schema`, and `is_claim=true` transitions and never post to channels. In writable channels, plain final text posts if the agent didn't call `send`; `NO_REPLY` stays silent; a `raft-send` fenced block specifies the exact body. Sending a message never changes task state by itself.
- **Archived channels**: Once a task hits a `terminal` state, its Task Channel becomes read-only. Members can still `read` it or `send` follow-ups elsewhere, and final text is never posted back into an archived channel.

For where scenario authors write domain instructions, see [Where Scenario Prompts Live](03-scenario-protocol.md#where-scenario-prompts-live).

---

[Previous · 01 Design & Architecture](01-design-and-architecture.md) · [Concepts Index](README.md) · [Next · 03 Scenario Protocol](03-scenario-protocol.md)
