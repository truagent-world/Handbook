# Environment Setup

Install TruLab and its companion services once to run live multi-agent experiments from the Web UI or the CLI. Offline validation, Case management, and offline reporting only need Python 3.9+ and built-in `sqlite3`.

## Prerequisites

| Component | Requirement | Notes |
| --- | --- | --- |
| **TruLab** | Python `>= 3.11` for `--session-admin` | Python `>= 3.9` is enough for offline work and site preview. Live runs require a local administrator account for the temporary sandbox session. |
| **Raft** | Git, Node.js `24` (recommended), `pnpm` | Source located at `~/code/raft-source`. Raft handles agent messages and shared work on port `13051`. |
| **Agent Runtime** | `pi` or `dsh` (or custom `command`) | **Pi** works with DeepSeek, Kimi, Gemini, and OpenAI (requires Node.js `>= 22.19`). **dsh** uses DeepSeek Harness and `zstd`. |
| **Companion Repos** | `../Scenarios` and `../Frontend` | Place beside `TruLab` (or configure `TRULAB_SCENARIOS_DIR` / `TRULAB_FRONTEND_DIR`). Scenarios must live outside the `TruLab` directory. |

## First-Time Setup

### 1. Install the TruLab CLI

From the `TruLab` repository root, create the virtual environment and install `trulab`. Activate the virtual environment again whenever you open a new terminal:

```bash
./setup.sh
source .venv/bin/activate
trulab --help
```

### 2. Install an Agent Runtime

For **Pi**, install the pinned version used by TruLab. Make sure sandbox OS accounts can execute both `node` (Node.js `>= 22.19`) and `pi`:

```bash
npm install -g @earendil-works/pi-coding-agent@1.8.0
pi --version
```

For **dsh**, verify that both `dsh --version` and `zstd --version` are available (`brew install zstd` on macOS; `sudo apt install zstd` on Debian/Ubuntu).

### 3. Start Local Raft

If Raft is offline, start it from `~/code/raft-source` (run `pnpm install` only on first setup or after dependencies change; if your Raft setup uses containers, start your container runtime such as `colima start` first):

```bash
cd ~/code/raft-source
pnpm install
./raftdev start trulab
./raftdev ports trulab
cd -
```

Confirm that Raft listens on port **`13051`** and that `~/code/raft-source/.dev-env-trulab.json` exists.

### 4. Verify Readiness

From the `TruLab` root, run the built-in environment checker:

```bash
python3 tools/check_env.py --mode web --strict   # Web UI + live runs
python3 tools/check_env.py --mode cli --strict   # CLI + live runs
```

If any check fails, see [Environment & Troubleshooting](03-troubleshooting.md).

## Start a Local Web Session

From the `TruLab` repository root, run this command once per session to enable live multi-agent runs:

```bash
python3 -m trulab.web --session-admin --port 8766
```

- Enter your Mac password at the terminal prompt (characters stay hidden). This installs or updates the temporary sandbox helper without saving your password.
- Keep the terminal open and open `http://localhost:8766/` in your browser (or `http://localhost:8766/quick-start.html` for the 5-step builder). Enter your model API key in the browser; keys pass over `stdin` and are never persisted.
- For **preview-only mode** (no admin grant needed), omit `--session-admin`:
  ```bash
  python3 -m trulab.web --port 8766
  ```
- Running a custom scenario that includes a Python `WorldHandler`? Add `--allow-custom-handler` after reviewing the code (see [Custom Code & Extensions](02-custom-code.md)).
- Press **Ctrl+C** in the terminal to stop the server and end the temporary admin grant.

---

[Guide Index](README.md) · [Next · Web Quickstart](01-web-quickstart.md) · [03 Troubleshooting](03-troubleshooting.md)
