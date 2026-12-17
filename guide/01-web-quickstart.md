# Web Quickstart

Use TruAgent’s visual 5-step **Quick Start** builder (**Scenario → Agents → World → Tasks → Run**) to configure and launch controlled multi-agent experiments in the browser.

> **Local backend required for live runs**: Start `python3 -m trulab.web --session-admin --port 8766` (see [Environment Setup](00-setup.md)) and open `http://localhost:8766/quick-start.html`. On the public static site, Quick Start provides an offline preview and bundled templates only. Prefer the terminal? See [CLI Quickstart](01-quickstart.md).

## Your First Run

1. Open **Open Library → Run** in Quick Start (`http://localhost:8766/quick-start.html#open-library/run`). It loads five agents and all six tasks. To focus on the two concurrent edits, open **Tasks**, keep **Resolve a duplicate book entry** and **Investigate books dated 2098** selected, and uncheck the rest. Select **Review and Run**.
2. Under **Configure**, Quick Start selects **Pi** by default. Choose a provider and model, then enter your API key. For DeepSeek, you can also switch to **dsh**. The default time limit is **10 minutes**; select **Custom** to set a limit from 1 to 60 minutes.
3. Quick Start checks your environment automatically. If **Environment** turns red, fix the issues listed in [Environment & Troubleshooting](03-troubleshooting.md) and select **Environment** again.
4. When the check turns green, select **Start**. Open **Chat** or **Trace** from the status bar to follow the run live.

The task count includes scheduled tasks. When it reaches 100%, agents can still discuss results or work on follow-ups. Quick Start waits for **30 continuous seconds** with no active agents, ready work, pending retries, or `blocking: true` events (matching `--idle-timeout 30` in the CLI). The time limit still applies.

In **Run History**, **Converged** and **Time limit reached** explain why the run ended, while **Completed** and **Incomplete** describe the selected work. A run can converge with unfinished tasks if no agent has another turn to take — see [How a Run Ends](../concepts/03-kernel-design.md#how-a-run-ends).

## Check the Result

After the run finishes, go to **Run → Run History**. **Current** shows the full results for this scenario or case.

Did the corrected year survive the move? Follow the report about *Conspiracy of Bones* from the first message to the final edit:

- **Chat** — Under **Tasks**, open **Resolve a duplicate book entry** to see who took the report. Check **Channels** for the handoff between the Catalog Editor and the Librarian.
- **Trace** — In **Metro map**, select a blue diamond to read a message or a green bar to inspect an execution. If the Librarian’s move was rejected, select the red minus to see why. Look for a fresh read (open circle) followed by a write (solid circle).
- **Files** — Select the file count on the run card to download the records. Check the publication year for `OL40459144M` and follow the old link.

> The fix worked if the edition still shows **2020** and both links reach the same book.

## Choose a Scenario

A **Scenario** defines the environment, agents, and tasks. Quick Start displays three domain scenarios in the default catalog, while all five built-in packages can be validated and run from the CLI (full breakdown in [Scenarios](../scenarios/README.md)):

- **[Open Library](../scenarios/openlibrary_sampled.md)** — Do concurrent edits overwrite each other? Check the revision history (see the [recorded Open Library studies](https://truagent-world.github.io/TruLab.html#exploration) or the [simulated concurrent-edits example](https://truagent-world.github.io/case.html?id=concurrent-edits)).
- **[Retail Operations](../scenarios/tau_retail_fulfillment.md)** — Can a [duplicate request](https://truagent-world.github.io/case.html?id=duplicates) trigger a second refund? Check the order history.
- **[Scientific Research](../scenarios/science_virtual_lab.md)** — Did someone else [verify the result](https://truagent-world.github.io/case.html?id=coordination)? Compare the author and reviewer.
- **[CooperBench](../scenarios/cooperbench.md)** *(CLI)* — How do two developers coordinate overlapping edits and Git merge conflicts?
- **[Scenario Template](../scenarios/scenario_template.md)** *(CLI)* — Minimal starter package with L1 rules and an L2 `WorldHandler`.

<details>
<summary>Set up your own scenario</summary>

Select **Create Custom Scenario** in Quick Start. Describe the work in **Scenario**, assign roles in **Agents**, add resources and permissions in **World**, then define the work in **Tasks**.

Review your settings under **Run → Final configuration → Preview scenario.json**. For rules the visual editor does not cover, see [Custom Code & Extensions](02-custom-code.md).

</details>

## Compare Cases

Does checking the latest version before a move reduce conflicts? Save two versions of the Open Library setup as separate **Cases**:

1. Under **Run → Final configuration**, choose **Save → Save as Case**. Select the parent scenario and name the case `baseline`.
2. Reopen `baseline`. In **Agents**, add one instruction for the Librarian:
   > Read the latest edition record just before moving it.
3. Save as `read_before_move`. Reusing an existing name updates that case in place.
4. Run each case several times with the same model, starting data, schedule, and time limit. In **All Runs**, select a row by run ID or time to review its results.

Count how often both edits survived, and compare retries and token usage across the two cases.

## Token Usage

TruLab tracks token usage for every run and shows the latest count in the status bar while agents work.

Under **Run → Run History**, expand a run’s token total to see usage by **Agent**, **Model**, or **Task**. Each view breaks down the same total (never sum across them), combining four disjoint buckets: uncached input, cache reads, cache writes, and output.

> **Token usage unavailable** means the run has no recorded counts. For **Partial data**, check **Coverage** (for example, `8/10` means eight of ten records include token counts). A dash (`—`) means the count is unknown. See [Token Usage Specification](../reference/usage.md) for the full schema and deduplication rules.

<details>
<summary>Download usage data or generate an offline report</summary>

Select the file count on a run card to download `usage.json` (`by_agent`, `by_model`, and `by_task`; work without a task ID appears under `unknown` / **No linked task**).

To rebuild `report.md` and `usage.json` offline from saved data, replace `DemoRun` with your run ID (no model calls are made):

```bash
trulab runs list
trulab runs show DemoRun
trulab report DemoRun
```

</details>

---

[Previous · Environment Setup](00-setup.md) · [Guide Index](README.md) · [Next · CLI Quickstart](01-quickstart.md)
