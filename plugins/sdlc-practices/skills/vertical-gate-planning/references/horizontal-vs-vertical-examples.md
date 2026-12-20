# Horizontal phases vs. vertical gates

Ask after every proposed gate: **What can a caller run now, and what result
would prove it works?** If the answer depends on a later gate, narrow the
use case rather than cutting the path in half.

## Example 1: Inventory import

**Horizontal:** G1 database schema → G2 parser → G3 command → G4 tests.
Nothing can be imported through the command until G3. A parser test cannot
prove that quantities survive a restart.

**Vertical:** Start with one valid row, then expand the supported cases.
Use the real command and a disposable database. Reset it before each scenario.

| Gate | Demonstration | Non-negotiable exit |
|---|---|---|
| G1 — import one item | Run `stock import one.csv` with header `sku,qty` and row `A12,3`. Run `stock show A12` in a new process. | Import exits 0; lookup returns quantity 3. A negative quantity exits nonzero and writes nothing. Existing lookup tests pass. |
| G2 — import a batch atomically | Import rows `A12,3` and `B07,2`, then repeat from empty with the second quantity set to `-2`. | Both valid rows persist. The invalid batch identifies line 3 and persists neither row. Replay G1 and the baseline suite. |
| G3 — retry without double counting | Run the same valid batch twice against one database. | Both imports must exit 0. After each import, verify that the database contains exactly two items: `A12` with quantity 3 and `B07` with quantity 2. Replay G1, G2 and the baseline suite. |

**Parallel work inside G1:** Agree on the command, CSV format and exit codes
first. Assign the import path and registration to one writer and the
black-box scenarios and CSV fixtures to another. Run both packages together
after integration. Do not start batch support while G1 is still open.

**Example scorecard update:** If the import and baseline pass but the invalid
row persists, record `0/3 gates accepted`, `G1 Blocked · 2/3 checks`, the
revision and failing transcript, and `Next: import writer to validate before
writing; rerun all G1 checks`. A merged parser does not change the score.

## Example 2: Replace a report exporter

**Horizontal:** Port all formatting helpers, rebuild the storage layer, then
connect the download button. This spends time on legacy code before proving
which behavior matters.

**Vertical:** Run the old and new paths against the same sanitized reports.
Reuse the existing access check. Discard a legacy layout helper only after
comparing the output that consumers actually read.

1. **G1 — download one report.** Open a report with one row, select Download,
   and parse the returned file. Require the same column order and values as
   the baseline. Confirm an unauthorized viewer receives no file and the
   existing access tests pass.
2. **G2 — download reports with quoted text.** Export a row containing
   `Oak, "large"` and a line break. Require one parsed row with the original
   field intact. Rerun G1 and baseline checks.
3. **G3 — export the largest supported report.** For an illustrative 30-second
   client timeout, reserve 5 seconds for transfer and require generation in
   at most 25 seconds on each of five runs of the agreed 50,000-row fixture
   on the same runner. Compare every parsed row and rerun G1 and G2.
   Replace these example limits with measured constraints before approval.

If G3 changes column order, reopen G1, suspend later gates and retain the
failed comparison. Restore the contract, then rerun affected checks in order.
Do not silently redefine parity to accept the new output.
