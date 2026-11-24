# k8s-capacity-planner: code walkthrough

How to explain this project in an interview. Read it next to the code and [architecture.md](architecture.md).

## 1. The 30-second version

> "Platform teams get asked 'how many nodes of which type do we need, and what will it cost?'. `capplan` reads a
> cluster's pods, computes each pod's real request the way the scheduler does (init containers, native sidecars,
> DaemonSet overhead), and packs them onto EC2 types with 2-D bin-packing heuristics using real EKS allocatable
> capacity and prices. To know how good the heuristic is, I wrote an exact branch-and-bound solver: First-Fit
> Decreasing was optimal in 77% of 300 random cases and never more than one node off. A segment tree makes first
> fit 10–20× faster at 20,000 pods with identical results."

## 2. File map

| File | What it does |
|---|---|
| `capplan/model.py` | `Resources` (integer millicores / MiB), `Pod`, `NodeType`, `Node` (a bin) |
| `capplan/allocatable.py` | EKS AMI formulas: what's really schedulable on each instance type |
| `capplan/kube.py` | Read pods from the API or JSON; effective request incl. init containers and sidecars; anti-affinity groups |
| `capplan/packing.py` | Lower bound, FFD, BFD, FFD with a segment tree, validation |
| `capplan/exact.py` | Branch and bound for the true minimum (small instances) |
| `capplan/fleet.py` | Price every instance type, then right-size each node into a mixed fleet |
| `capplan/report.py`, `cli.py` | Markdown report, the `capplan` command |
| `capplan/bench.py` | Heuristic-vs-optimal and speed benchmarks (the README numbers) |
| `e2e/run.sh` | kind cluster: read real pods through the API server |

## 3. One run traced: `capplan plan --region ap-south-1`

1. `kube.workload_from_pod_list` → each pod's **effective request**:
   `max(sum(app) + sum(sidecars), max over init containers(init + sidecars started before it))`; DaemonSet pods
   become per-node overhead; static and finished pods are skipped.
2. `model.load_catalog` → instance types for the region, sorted by price; `allocatable` via the EKS formulas
   (e.g. m6i.large: 1930m CPU, 7518 MiB, 29 pods).
3. `fleet.single_type_plans` → for each type that can hold the largest pod: pack (BFD/FFD), `validate`, price.
4. `fleet.right_size` → swap each packed node for the cheapest type that still holds its load.
5. `report` → Markdown with the cheapest plans, utilisation, and the lower bound (to show how close to optimal).

## 4. Deep dives (pick one)

### a) Why heuristics, and how good they are

- Packing pods onto the fewest nodes is **vector bin packing: NP-hard**. Schedulers and autoscalers use greedy
  heuristics: **First-Fit Decreasing** (biggest pod first, into the first node with room) and **Best-Fit
  Decreasing** (into the node left tightest).
- "Biggest" = **dominant share** (max of CPU fraction and memory fraction), so CPU-heavy and memory-heavy pods
  compare fairly.
- **Lower bound** = max(total CPU / node CPU, total memory / node memory, pods / max-pods, largest anti-affinity
  group). If a plan hits it, it's provably optimal; it did in 248/300 cases.
- **Branch and bound** proves the true optimum on small inputs: DFS over placements, pruned when a branch can't beat
  the best so far, with symmetry breaking (identical nodes tried once; only one new node per step).

### b) The segment tree

- Linear-scan first fit is O(n·b): every pod scans every node. At 20,000 pods that takes minutes.
- The tree stores, per subtree, the max free CPU, max free memory and max free pod slots. To find the leftmost node
  that fits, descend left-first and **skip any subtree whose maxima can't hold the pod**. Update after placing: O(log b).
- The three maxima can come from different nodes, so a subtree can pass the check and still fail → backtrack.
  Worst case O(b), typically O(log b). Property tests check it gives the **identical** placement to the scan.

### c) The cost of HA

Required pod anti-affinity is a conflict constraint (same key never on one node). On the 40-service sample, keeping
replicas on separate nodes moved the cheapest plan from 4 big nodes to 19 smaller ones: **+9% cost**, a number
worth knowing before buying capacity.

## 5. Questions you'll likely get (with short answers)

| Question | Answer |
|---|---|
| Why integers for resources? | Exact arithmetic: no floating-point drift in sums and comparisons. |
| Why not use Karpenter's own simulation? | That works at runtime; this answers planning and budget questions offline, and shows the gap to optimal. |
| What doesn't it model? | Topology spread across zones, taints/affinity beyond hostname anti-affinity, Spot interruption, future growth. Those are the next features. |
| BFD vs FFD? | Very close in quality here (FFD slightly better on this distribution). BFD is the CLI default; `--strategy ffd` uses the segment-tree version, the one to use at large scale. |
| How do you trust the allocatable numbers? | They follow the EKS AMI bootstrap formulas, with the m6i.large example checked against a real node's reported allocatable. |

## 6. Practise before the interview

1. `pip install -e ".[dev]" && pytest -q` (34 tests).
2. `capplan sample --out pods.json && capplan plan --pods pods.json --region ap-south-1`; then
   `capplan sample --ha --out ha.json` and plan again: see the anti-affinity cost.
3. `capplan bench --trials 50` and read the optimal-vs-heuristic table; try `--strategy ffd` vs `bfd` on `plan`.
4. **Small change to make yourself:** add a zone-spread constraint (replicas across 3 AZs → nodes in multiples of
   3), or a Spot price column next to on-demand in the report. (`--headroom 0.15` already inflates requests.)
