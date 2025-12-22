A quick reference for explaining dashboard metrics to customers.

## Key Metrics Cards

| Metric | What It Means | Customer Talking Point |
|--------|---------------|------------------------|
| **Total Cells** | Number of Diego cells (VMs that run app containers) | "This is your raw compute capacity - more cells means more room for workloads" |
| **Utilization %** | Percentage of total memory actively consumed by running apps (see calculation below) | "This shows how efficiently you're using what you've paid for. Below 50% means opportunity to consolidate; above 80% means you're running hot" |
| **Avg CPU %** | Average processor load across all cells | "Sustained >70% means apps are competing for CPU cycles - you'll see latency increase" |
| **Unused Memory** | Memory apps reserved but aren't actually using (see calculation below) | "This is allocated capacity that apps aren't currently consuming - may be an optimization opportunity" |

### How Total Memory Is Calculated

**Total Memory** = Sum of `memory_mb` across all Diego cells (filtered by isolation segment if selected)

Each cell's `memory_mb` is the **raw VM capacity** - what the Diego cell VM was sized to in BOSH/vSphere.

**Example:**

| Cell | VM Memory |
|------|-----------|
| diego_cell/0 | 16,384 MB |
| diego_cell/1 | 16,384 MB |
| diego_cell/2 | 32,768 MB |
| **Total** | **65,536 MB (64 GB)** |

### Raw Capacity vs App-Available Capacity

| Tab | Capacity Used | Notes |
|-----|---------------|-------|
| **Dashboard** | Raw VM capacity | Does NOT subtract system overhead |
| **Scenario Analysis** | App-available capacity | Subtracts overhead % (default 7%) |

**Why the difference?**

The Dashboard shows what you have (raw infrastructure). The Scenario Analysis shows what apps can actually use after Diego/Garden reserves memory for itself.

**Customer clarification:** "The Dashboard utilization is based on total VM memory. In reality, about 7% is reserved for system overhead, so app-available capacity is slightly less. The Scenario Analysis tab accounts for this."

### How Unused Memory Is Calculated

**Unused Memory** = Total Requested − Total Actually Used

This is calculated from **apps**, not cells:

```text
For each app:
  Requested Total = requested_mb × instances
  Actual Total = actual_mb × instances

Wasted = Sum(Requested Total) - Sum(Actual Total)
```

**Example:**

| App | Instances | Requested/Instance | Actual/Instance | Total Requested | Total Used | Wasted |
|-----|-----------|-------------------|-----------------|-----------------|------------|--------|
| api-gateway | 4 | 1024 MB | 780 MB | 4,096 MB | 3,120 MB | 976 MB |
| auth-service | 3 | 512 MB | 420 MB | 1,536 MB | 1,260 MB | 276 MB |
| web-ui | 6 | 768 MB | 580 MB | 4,608 MB | 3,480 MB | 1,128 MB |
| **Total** | | | | **10,240 MB** | **7,860 MB** | **2,380 MB** |

**Key insight:** This is memory apps *reserved* (their CF memory quota set via `cf push -m` or manifest) but aren't *consuming* at runtime. Diego won't schedule other apps into this space because it's allocated - it's "claimed but idle" capacity.

**Customer clarification:** "Unused memory isn't necessarily bad - it's headroom for your apps to spike. But if apps consistently use only 50% of what they requested, you're paying for capacity that's never consumed. That's the right-sizing opportunity."

### Where Does Actual Memory Data Come From?

**Live Data Source: CF Log Cache**

```text
Diego Container → Garden → Loggregator → Log Cache → Backend → Frontend
```

| Component | Role |
|-----------|------|
| **Garden** | Container runtime - tracks real memory consumption per container |
| **Loggregator** | Collects and forwards container metrics |
| **Log Cache** | Stores recent metrics (queryable via API) |
| **Backend** | Queries `log-cache.sys.<domain>/api/v1/read/{appGUID}` |

The backend:

1. Fetches `memory` or `memory_bytes` gauge metrics (last 5 minutes)
2. Averages values across instances and time window
3. Converts from bytes to MB

**Fallback behavior:** If Log Cache is unavailable or returns no data, `actual_mb` defaults to `requested_mb` (the quota). This means you'll see 0% waste for those apps.

**Mock data:** The sample data in the frontend uses illustrative values, not real metrics.

**Customer clarification:** "Actual memory comes from real-time container metrics. Diego's Garden runtime tracks what each container is actually consuming, and we pull that from Log Cache. If you're seeing actual equal to requested for all apps, Log Cache might not be returning data - check that Loggregator is healthy."

---

## Diego Cells Detail Table

| Column | What It Means |
|--------|---------------|
| **Cell** | Diego cell VM name (e.g., `diego_cell/0`) |
| **Segment** | Isolation segment - used to separate workloads (prod, dev, compliance, etc.) |
| **Capacity** | Total memory on this cell (VM size) |
| **Allocated** | Memory reserved by apps scheduled here (sum of memory quotas) |
| **Used** | Memory actually consumed by running processes |
| **CPU %** | Current CPU utilization. Color-coded: green <50%, amber 50-70%, red >70% |
| **Utilization Bar** | Visual of Used/Capacity - how "full" the cell is |

### Key Insight: Allocated vs Used Gap

The difference between Allocated and Used represents per-cell waste:

- **Allocated = 12 GB, Used = 9 GB** means 3 GB is reserved but idle
- This is memory no other app can use, even though it's not being consumed

---

## Cell Capacity Chart (Stacked Bar)

| Segment Color | What It Represents |
|---------------|-------------------|
| **Blue (Used)** | Memory actively consumed by app processes |
| **Green (Allocated unused)** | Reserved by apps but sitting idle |
| **Gray (Available)** | Free capacity for new apps |

### Reading the Chart

- **Lots of green?** Apps are over-provisioned - right-sizing opportunity
- **Little gray?** Running hot - consider adding cells or right-sizing
- **Uneven bars?** Workload imbalance - some cells overloaded while others idle

---

## Isolation Segments Pie Chart

Shows cell distribution across segments. Use to answer:

- "Do we have enough production capacity relative to dev?"
- "Are segments sized appropriately for their workload?"
- "Should we rebalance cells between segments?"

---

## Right-Sizing Recommendations

Apps appear here when they have >15% memory overhead (requested vs actual).

| Column | What It Means |
|--------|---------------|
| **Overhead %** | Extra memory requested vs actually used. >30% = significant waste |
| **Requested** | Memory quota set by developers |
| **Actual Usage** | Memory consumed at runtime |
| **Recommended** | Suggested quota: actual usage + 20% headroom |
| **Savings/Instance** | Memory reclaimed per instance by right-sizing |

### Example Conversation

> "This app requests 1024 MB but only uses 780 MB. If you reduce the quota to 936 MB (actual + 20% buffer), you reclaim 88 MB per instance. With 4 instances, that's 352 MB back in your capacity pool."

### Why 20% Buffer?

The recommended value adds 20% headroom above actual usage to account for:

- Memory spikes during peak load
- Garbage collection overhead
- Safety margin against OOM kills

---

## What-If Mode (Dashboard Tab)

Toggle this on via the **What-If Mode** button (right of the Segment dropdown). It opens a panel asking: **"What if I enabled memory overcommit? How many more apps could I run?"**

### The Slider: Memory Overcommit Ratio

| Value | What It Means |
|-------|---------------|
| **1.0x** | No overcommit - Diego only schedules apps up to physical capacity |
| **1.5x** | Sell 50% more capacity than physically exists |
| **2.0x** | Sell twice the physical capacity (high risk) |

**Slider range:** 1.0x to 2.0x. The tool caps at 2.0x because higher ratios are generally not recommended for production. Note that real deployments (especially labs) may run higher - see the "Lab Configuration Example" below showing 3.75x overcommit on constrained hardware.

**What overcommit does:** Normally Diego won't schedule an app if total requested memory exceeds cell capacity. With overcommit, Diego pretends you have more memory than you do, betting that apps won't all use their full quota simultaneously.

### How the Metrics Are Calculated

```console
Total Cell Memory = Sum of each cell's `memory_mb`
New Capacity = Total Cell Memory × Overcommit Ratio
Potential Instances = floor(New Capacity / 512MB)
Additional Capacity = Potential Instances - Current Instances
```

| Metric | Calculation | What It Tells You |
|--------|-------------|-------------------|
| **New Capacity** | Total cell memory × ratio | "Virtual" capacity after overcommit |
| **Current Instances** | Count of running app instances | What you have now |
| **Additional Capacity** | (New Capacity / 512MB) − Current | How many more apps could fit |

### The 512MB Assumption

The calculation assumes an "average" app instance uses 512MB. This is a rough estimate for quick math. Real-world apps vary widely (256MB to 4GB+), so treat this number as **directional, not precise**.

**Example:** If the tool says "+200 instances," think "we could fit roughly 200 more small-to-medium apps" rather than exactly 200.

### Customer Guidance on Overcommit

| Ratio | Risk Level | When to Use |
|-------|------------|-------------|
| **1.0x** | None | Mission-critical workloads, compliance requirements |
| **1.2-1.3x** | Low | Well-understood workloads with predictable memory patterns |
| **1.5x** | Medium | Dev/test environments, stateless apps that restart gracefully |
| **2.0x** | High | Only with robust monitoring and auto-scaling; expect occasional OOM |

**Key risk:** If apps spike memory simultaneously, Diego will OOM-kill containers. Use overcommit only with good observability and understanding of workload patterns.

### When to Use What-If Mode

| Use Case | What You're Exploring |
|----------|----------------------|
| **Exploring density options** | "Could we fit more workloads without buying hardware?" |
| **Understanding risk** | "What's the blast radius if we overcommit?" |
| **Right-sizing decisions** | "Should we right-size apps first, or just overcommit?" |
| **Capacity planning** | "How much buffer do we have before we need more cells?" |

### Customer Talking Point

> "If you slide to 1.5x, you're telling Diego 'pretend we have 50% more memory.' That means we could theoretically run 50% more app instances. The catch: if all apps spike memory at once, you'll get OOM kills. This is a tradeoff between density and safety. Most customers start with right-sizing before considering overcommit."

### How to Actually Implement Overcommit in TAS

**Location:** Ops Manager → TAS/TPCF Tile → **Advanced Features**

Look for these fields:

- **Diego Cell memory capacity** (in MB)
- **Diego Cell disk capacity** (in MB)

**How it works:** You enter the **total amount** Diego should advertise, not a multiplier. So if your cells are 32 GB VMs and you want 1.5x overcommit, enter `49152` MB.

| Cell VM Size | 1.0x (no overcommit) | 1.3x | 1.5x | 2.0x |
|--------------|---------------------|------|------|------|
| 32 GB | 32768 MB | 42598 MB | 49152 MB | 65536 MB |
| 64 GB | 65536 MB | 85197 MB | 98304 MB | 131072 MB |
| 128 GB | 131072 MB | 170394 MB | 196608 MB | 262144 MB |

**Lab Configuration Example:**

A Small Footprint TPCF lab with limited resources:

- **Cell VM:** 4 vCPU, 16 GB RAM (16,384 MB)
- **Diego Cell memory capacity:** 61,440 MB
- **Calculated ratio:** 61,440 ÷ 16,384 = **3.75x overcommit**

This aggressive ratio maximizes density on constrained lab hardware. Works because lab apps typically have low utilization. **Not recommended for production** - you'd see OOM kills under real traffic.

| Ratio | Risk Level | Typical Use |
|-------|------------|-------------|
| 1.0-1.3x | Low | Production, mission-critical |
| 1.5-2.0x | Medium | Dev/test, well-understood workloads |
| 2.0-3.0x | High | Labs, demos, low-traffic environments |
| 3.0x+ | Very High | Labs with minimal app utilization |

**VMware's official guidance:**

> "Because of the risk of app failure and the deployment specific nature of disk and memory use, VMware has no recommendation for how much, if any, memory or disk space to overcommit."

**The risk:** If apps spike memory simultaneously, the Linux OOM killer activates, Garden containers get killed, and Diego attempts to reschedule them. If no capacity exists, apps stay down.

**Documentation:**

- [Installing and Configuring TAS for VMs - EAR 6.0](https://techdocs.broadcom.com/us/en/vmware-tanzu/platform/elastic-application-runtime/6-0/eart/installing.html)
- [Installing and Configuring EAR Windows 10.3](https://techdocs.broadcom.com/us/en/vmware-tanzu/platform/elastic-application-runtime/10-3/eart/installing.html)

---

## Data Sources

| Mode | Source | Notes |
|------|--------|-------|
| **Mock Data** | Hardcoded sample data | For demos and UI development |
| **Live Data** | Backend API (`/api/dashboard`) | Real metrics from CF/BOSH/vSphere |

The backend aggregates data from:

- **Cloud Foundry API** - App instances, memory quotas
- **BOSH** - Diego cell VMs, capacity
- **vSphere** (optional) - VM-level metrics

---

## Quick Formulas

```console
Utilization % = (Total Used Memory / Total Cell Capacity) × 100

Unused Memory = Sum(App Requested × Instances) - Sum(App Actual × Instances)

Overhead % = ((Requested - Actual) / Requested) × 100

Recommended Quota = Actual Usage × 1.2

Overcommit Capacity = Physical Capacity × Overcommit Ratio
```

---

## Common Customer Questions

**Q: Why is utilization low but we're told we need more capacity?**
A: Look at Allocated vs Used. High allocation with low utilization means apps are over-provisioned. Right-size apps before adding cells.

**Q: What's a healthy utilization target?**
A: 60-75% gives headroom for spikes and deployments. Below 50% suggests consolidation opportunity. Above 80% risks capacity exhaustion during deploys.

**Q: Should we enable overcommit?**
A: Only if you understand your workload patterns and have monitoring in place. Start conservative (1.2x) and increase gradually while watching for OOM events.

**Q: How do we know which apps to right-size first?**
A: Sort by Potential Savings (overhead × instances). Apps with high instance counts and high overhead yield the biggest wins.

---

# Scenario Analysis Tab

The Scenario Analysis tab answers: **"Will my workload fit if I change my cell configuration?"**

---

## Data Sources (Scenario Tab)

| Source | Description |
|--------|-------------|
| **Upload JSON** | Manual infrastructure data (clusters, cells, apps) |
| **vSphere Live** | Real-time data from vSphere via backend |
| **BOSH Live** | Real-time data from BOSH Director via backend |
| **Sample Data** | Pre-loaded example datasets for demos |

Data is cached in localStorage so it persists across browser sessions.

---

## Proposed Configuration Inputs

### Resource Types to Analyze

You can select which resources to include in the analysis:

| Resource | What It Analyzes |
|----------|------------------|
| **Memory** | RAM capacity and utilization (always recommended) |
| **CPU** | vCPU allocation (coming soon) |
| **Disk** | Persistent disk capacity per cell |

### VM Size Presets

Common Diego cell VM sizes:

| Preset | vCPU | Memory | Use Case |
|--------|------|--------|----------|
| Small | 4 | 32 GB | Dev/test, low-density |
| Medium | 8 | 64 GB | General purpose |
| Large | 16 | 128 GB | High-density production |
| Custom | User-defined | User-defined | Specific requirements |

### Cell Count

Number of Diego cells in the proposed configuration. Start with your current count and adjust to see impact.

---

## Advanced Options

### Memory Overhead %

System memory reserved for Garden containers and Diego components.

| Value | Meaning |
|-------|---------|
| **7% (default)** | Standard overhead based on TAS documentation |
| **1-5%** | Aggressive - may cause memory pressure |
| **10-20%** | Conservative - leaves more buffer for system |

**Customer guidance:** "This is memory Diego reserves for itself before allocating to apps. The default 7% is well-tested. Only adjust if you have specific requirements or are seeing system memory issues."

### Hypothetical App

Add a theoretical app to see if it would fit in the proposed configuration.

| Field | What It Means |
|-------|---------------|
| **App Name** | Identifier for the hypothetical workload |
| **Instances** | Number of app instances to add |
| **Memory/Instance** | RAM each instance requires (GB) |
| **Disk/Instance** | Disk each instance requires (GB) |

**Use case:** "We're planning to deploy a new service with 50 instances at 2GB each. Will it fit without adding cells?"

### TPS (Tasks Per Second) Performance Curve

Models how scheduling throughput (Tasks Per Second) degrades as cell count increases.

| Cells | Default TPS | Explanation |
|-------|-------------|-------------|
| 1 | 284 | Single cell baseline |
| 3 | 1,964 | Peak efficiency zone |
| 9 | 1,932 | Still near peak |
| 100 | 1,389 | Noticeable degradation |
| 210 | 104 | Severe degradation |

**Customer insight:** "Diego's scheduler (BBS) slows down with more cells due to coordination overhead. This curve helps predict if your proposed scale will cause scheduling bottlenecks."

---

## Results: Overall Status Banner

The big "Will It Fit?" answer at the top:

| Status | Meaning | Action |
|--------|---------|--------|
| **✓ YES** (green) | Configuration meets all requirements | Proceed with confidence |
| **⚠ MAYBE** (amber) | Warnings to review | Check recommendations before proceeding |
| **✗ NO** (red) | Critical issues or over-capacity | Adjust configuration before proceeding |

---

## Results: Capacity Gauges

### N-1 Capacity (Shield icon)

**What it measures:** Infrastructure utilization relative to N-1 host capacity. Can all Diego cell VMs and platform VMs fit on the remaining ESXi hosts if one host fails?

| Value | Status | Meaning |
|-------|--------|---------|
| **< 75%** | Good | Safe headroom - vSphere HA can restart all VMs after host failure |
| **75-85%** | Warning | Tight - may struggle to restart all VMs after host failure |
| **> 85%** | Critical | At risk - insufficient host capacity to survive a host failure |

**Customer explanation:** "N-1 protection means if any single ESXi host fails, vSphere HA must be able to restart all VMs on the remaining hosts. This gauge shows what percentage of N-1 capacity your Diego cells and platform VMs consume. If it's above 85%, a host failure could mean some VMs can't restart - and that includes your Diego cells running apps."

**Key distinction:** N-1 is about **host** failure (ESXi/infrastructure level), not **cell** failure (Diego VM level). Fault Impact (below) measures the app-level blast radius when a single Diego cell fails.

### Memory Utilization (Activity icon)

**What it measures:** App memory divided by total cell capacity.

| Value | Status | Meaning |
|-------|--------|---------|
| **< 80%** | Good | Healthy headroom |
| **80-90%** | Warning | Getting tight |
| **> 90%** | Critical | Near capacity exhaustion |

### Disk Utilization (Database icon)

**What it measures:** App disk usage divided by total cell disk capacity.

Same thresholds as Memory Utilization. Only shown if Disk is selected as a resource type.

### Staging Capacity / Free Chunks (Zap icon)

**What it measures:** Available 4GB "chunks" for staging new apps or running tasks.

| Chunks | Status | Meaning |
|--------|--------|---------|
| **> 400** | Good | Plenty of staging capacity |
| **200-400** | Warning | May queue during busy periods |
| **< 200** | Critical | Staging/task bottleneck likely |

**Customer explanation:** "When you `cf push`, Diego needs a 4GB chunk to build your app (staging). If chunks are low, pushes queue up and deployments slow down. This is separate from running app capacity."

---

## Results: TPS Performance

### What is TPS?

**TPS = Tasks Per Second** - the rate at which Diego's scheduler (BBS - Bulletin Board System) can place app instances onto cells.

A "task" in this context includes:

- Starting a new app instance (`cf push`, `cf start`)
- Stopping an instance (`cf stop`, `cf delete`)
- Scaling (`cf scale`)
- Restaging (`cf restage`)
- Crash recovery (Diego automatically restarts crashed containers)
- Rolling deployments

### Why TPS Matters

Diego's BBS scheduler is the central brain that decides which cell runs each app instance. When you `cf push`, BBS must:

1. Find cells with enough memory, disk, and available ports
2. Coordinate with all cells via the Locket service (distributed locking)
3. Update the desired state in the database
4. Wait for cells to claim and run the work

**The bottleneck:** BBS must coordinate across ALL cells. More cells = more coordination overhead = slower scheduling.

### The TPS Curve

The tool uses a performance curve based on Diego benchmarks:

| Cell Count | TPS | Notes |
|------------|-----|-------|
| 1 | 284 | Single cell baseline |
| 3 | 1,964 | **Peak efficiency** - sweet spot |
| 9 | 1,932 | Still near peak |
| 100 | 1,389 | ~30% degradation |
| 210 | 104 | **Severe degradation** - 95% drop from peak |

**Key insight:** Peak TPS occurs around 3-10 cells. Beyond ~50-100 cells, scheduling overhead becomes significant. At 200+ cells, the scheduler can become a bottleneck.

### Impact on Platform Operations

| TPS Level | User Experience |
|-----------|-----------------|
| **High (>1500)** | `cf push` completes quickly, scaling is instant, crash recovery is fast |
| **Medium (500-1500)** | Noticeable delays during busy periods, but acceptable |
| **Low (100-500)** | Slow deployments, scaling takes seconds instead of milliseconds |
| **Critical (<100)** | Deployment queues build up, autoscaling can't keep up with demand |

### Real-World Scenarios

**Scenario 1: Burst deployments**

A team runs CI/CD pipelines that push 50 apps simultaneously. At 1,964 TPS, this completes in ~0.5 seconds of scheduler time. At 104 TPS, it takes ~10 seconds - and if other teams are also deploying, you get queuing.

**Scenario 2: Crash storms**

A shared dependency fails, crashing 500 app instances. Diego tries to restart them all. At high TPS, recovery is fast. At low TPS, apps stay down longer while waiting for scheduler capacity.

**Scenario 3: Autoscaling response**

Traffic spike triggers autoscaler to add 100 instances. If TPS is degraded, the scaling response is delayed, and users experience poor performance until instances come online.

### Results Display

Shows estimated scheduling throughput for current vs proposed configuration.

| Field | Meaning |
|-------|---------|
| **Current TPS** | Scheduling rate with current cell count |
| **Proposed TPS** | Projected rate with proposed cell count |
| **Status** | optimal (green) / degraded (amber) / critical (red) |
| **Change %** | Improvement or degradation percentage |

### TPS Status Thresholds

| Status | % of Peak TPS | Meaning |
|--------|---------------|---------|
| **Optimal** | ≥ 80% | Scheduler performing well |
| **Degraded** | 50-79% | Noticeable slowdown in cf push/restage |
| **Critical** | < 50% | Severe scheduling delays |

### Optimization Strategies

| Problem | Solution |
|---------|----------|
| Too many small cells | Use fewer, larger cells (e.g., 50×64GB instead of 200×16GB) |
| Need more capacity but TPS is degraded | Scale up cell size, not cell count |
| Already at max cell size | Consider multiple foundations or isolation segments with separate BBS |
| Temporary burst needs | Accept degraded TPS during peak, right-size for steady state |

### Customer Talking Point

> "There's a tradeoff between fault tolerance and scheduler performance. More cells means smaller blast radius when one fails, but Diego's scheduler has to coordinate across all of them. Past 100 cells, you'll see scheduling slow down. If you need more capacity, consider larger cells instead of more cells - or split into multiple foundations."

---

## Results: Metric Scorecards

| Metric | What It Means | Good Direction |
|--------|---------------|----------------|
| **Cell Count** | Number of Diego cell VMs | Depends on strategy |
| **App Capacity** | Total memory available for apps | Higher is more headroom |
| **Fault Impact** | Apps displaced if one cell fails | Lower is better |
| **Instances/Cell** | Average app instances per cell | Lower = more distributed |

### Fault Impact Deep Dive

**Calculation:** `total_app_instances / cell_count`

| Value | Risk Level | Meaning |
|-------|------------|---------|
| **< 25** | Low | Failure affects few apps |
| **25-50** | Medium | Moderate blast radius |
| **> 50** | High | Single failure = major impact |

**Customer explanation:** "If Fault Impact is 75, losing one cell displaces 75 app instances that must reschedule to surviving cells. If those cells are already at 85% utilization, you have a problem."

---

## Results: Cell Configuration Change

Visual comparison showing:

| Element | Description |
|---------|-------------|
| **Current** | Existing cell spec (vCPU × GB) and count |
| **Proposed** | New cell spec and count |
| **Arrow indicator** | "More redundant" / "Less redundant" / "No change" |
| **Capacity Change** | Net change in total GB |
| **Utilization Change** | How utilization % shifts |

**Redundancy logic:**

- More cells = more redundant (failure affects smaller portion)
- Fewer, larger cells = less redundant (failure has bigger impact)

---

## Results: Warnings & Recommendations

Contextual guidance based on the analysis:

| Severity | Meaning | Example |
|----------|---------|---------|
| **Critical** (red) | Must fix before proceeding | "Utilization exceeds 100% - insufficient capacity" |
| **Warning** (amber) | Should address | "N-1 utilization above 85% - limited failure tolerance" |
| **Info** (blue) | Advisory | "Consider larger cells to improve TPS" |

---

## Scenario Analysis Formulas

```text
App Capacity = (Cell Memory × Cell Count) × (1 - Overhead%)

N-1 Host Capacity = (Host Count - 1) × Memory per Host
N-1 Utilization = (Total Cell Memory + Platform VMs Memory) / N-1 Host Capacity × 100

Free Chunks = floor((Total Available Memory) / 4GB)

Fault Impact = Total App Instances / Cell Count

TPS = interpolated from TPS curve based on cell count
```

**Note on N-1:** The N-1 calculation is based on ESXi **host** count, not Diego cell count. This measures whether vSphere HA can restart all VMs if one host fails.

---

## Common Scenario Questions

**Q: I want to move from 20×32GB cells to 10×64GB cells. Is this okay?**
A: Total capacity is the same (640GB), but check Fault Impact and N-1 Utilization. Fewer cells = each failure hurts more.

**Q: Why does TPS go down when I add more cells?**
A: Diego's scheduler (BBS) has coordination overhead. Past ~50-100 cells, you may see scheduling slowdowns. The TPS curve models this.

**Q: What's a good starting point for cell sizing?**
A: 8 vCPU × 64GB is a solid general-purpose size. Larger cells (16×128) reduce scheduler overhead but increase fault impact.

**Q: How do I model adding a new application?**
A: Use Advanced Options → Add Hypothetical App. Enter the instance count and memory/disk requirements, then run the analysis.

**Q: The analysis says "MAYBE" - what should I do?**
A: Review the warnings section. Common issues: N-1 too tight, fault impact too high, or staging chunks too low. Adjust cell count or size accordingly.
