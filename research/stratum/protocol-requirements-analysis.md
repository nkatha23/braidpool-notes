# Stratum Layer — Protocol Requirements Analysis

Extracted from: Block-Settled EDCA paper (Mohd Zaid), Braidpool version roadmap,
`general_considerations.md`, `braid_consensus.md`. Cross-referenced against
current stratum code (PRs #472, #475, #477, #479 and the 6-month roadmap).

---

## A. New Items Implied by v0.1 Data Gathering Goals

### A1. Job Delivery Latency Instrumentation

**What it is:** The v0.1 phase needs to measure how long a job takes to travel
from template creation to miner receipt. There is no timing instrumentation in
the current code path.

**Why it matters to stratum:** Job delivery latency is the primary metric for
evaluating whether the stratum layer is fast enough for bead times of 150ms–1s.
Without measurements, v0.1 data gathering produces no actionable numbers.

**Touches:** `stratum.rs` — the `notify` path where `mining.notify` messages are
assembled and written to the downstream channel. Needs a `tokio::time::Instant`
recorded at template arrival and again at channel send, with the delta logged per
miner.

### A2. Coinbase Size Limit Enforcement

**What it is:** The roadmap notes that coinbase size limits must be measured from
real hardware. The committed metadata (parent bead hashes, UHPO commitment,
payout pubkey) grows with every new feature, and EDCA adds up to
`MAX_PAYOUT_OUTPUTS = 64` payout outputs. No current guard checks the **total**
coinbase size.

**Why it matters to stratum:** Stratum constructs the coinbase template and
communicates `coinbase1`/`coinbase2` to miners. If committed metadata / payout
outputs push the coinbase over what a miner's hardware accepts, miners submit
beads that are invalid or are rejected by the unit. There is **no tight Bitcoin
consensus coinbase limit** — the binding constraints are block weight (4M WU),
~100 kB standardness, and most importantly the **per-device hardware limit**,
which is unknown and is exactly what v0.1 data gathering must measure.

**What already exists (verified against dev, 2026-11-24):** component-level guards
only — `MAX_OP_RETURN_DATA = 80`, `MAX_COINBASE_SCRIPT_SIG = 100`,
`MAX_BRAIDPOOL_COMMITMENT_LEN = 72`, `MAX_EXTRANONCE_LEN = 32` in
`template_creator.rs`. The SV2 path has a `B064K` (64 kB) field cap in sv2-apps #1
`build_new_template`. EDCA #607 caps the payout **output count** at 64. **None** is
a total-coinbase-byte assert or a per-job size log. A2 is unbuilt in every PR and
on dev.

**Where it should live:** the coinbase is built in
**`template_creator.rs::build_braidpool_coinbase_from_template`** (not `stratum.rs`,
which only *splits* it into `coinbase1`/`coinbase2` for `mining.notify` ~L2377).
Put the measure + guard once in `template_creator.rs` so it covers **both** the
native stratum path and the SV2 path, rather than duplicating.

**Approach (v0.1, connection-limit-shaped like #657):**
1. `let size = serialize(&coinbase).len();` and `info!` it per job — the actual
   data-gathering deliverable, so operators report what their hardware accepts.
2. A `MAX_COINBASE_SIZE` const + optional `--max-coinbase-size` CLI arg
   (conservative default), asserted/warned before the job is issued.
3. Reconcile with EDCA: at 64 outputs the coinbase is ~2–3 kB (safe today); this
   guard becomes the real backstop once `MAX_PAYOUT_OUTPUTS` is raised toward the
   ~500 bitcoind output limit. See `sv2-integration.md` §4.2 and `edca-payouts.md` §3.

### A2b. Lazy Transaction Fetch (Phase 2 of Issue 1)

**Depends on:** Issue 1 (GlobalJobStore) — ✅ merged — **and** v0.1 data showing the
residual job-store memory actually matters. **Gate now measured (2026-11-24):
~34 MB worst case → A2b deferred** (see "Gate — measured" below).

**What it is:** `GlobalJobStore` stores `Arc<JobDetails>`, and `JobDetails` holds an
**owned** `stratum::BlockTemplate` whose `transactions: Vec<Transaction>` are only
needed if a miner finds a *full Bitcoin-difficulty* block (to rebuild the block for
submission). A2b drops those transactions from the stored template and fetches them
**lazily** at submit time from the `template_cache`
(`Arc<Mutex<HashMap<TemplateId, Arc<ipc::client::BlockTemplate>>>>` in
`ipc_template_consumer`) via the `template_id` on `DownstreamClient`. Memory per job
~500 kB → ~5 kB.

**Verified against dev (2026-11-24):** not implemented. `handle_submit` rebuilds the
block from `submitted_job.blocktemplate.transactions.clone()` (stratum.rs:960). The
duplication is **real** — the job store's `stratum::BlockTemplate` and the cache's
`ipc::client::BlockTemplate` are separate owned copies — so A2b does free the
job-store copy. **Plumbing cost:** `template_cache` is **not** reachable from
`handle_submit` today (it lives in `ipc_template_consumer`/lib.rs); threading it into
the submit path is the real work, not the fetch itself.

**Is it worth it? — not at v0.1 scale (measured).** After Issue 1, the job store holds
`GLOBAL_JOB_STORE_CAPACITY = 20` templates. A near-full block carries **~1.72 MB** of
transaction data (earlier ~500 kB/job estimate was low — that's the coinbase+overhead,
not a full block's txs), so the worst case is 20 × 1.72 MB = **~34 MB**. A2b reclaims
that down to kilobytes, but ~34 MB is modest next to the **`template_cache` (90
templates ≈ 45 MB)** — which A2b does **not** touch (it's the lazy-fetch *source*) —
and the overall node footprint. A2b only removes the 20-template duplication.

**Gate — measured (2026-11-24):** built the measurement as PR branch
`feat/job-store-memory-instrumentation` (worktree `.worktrees/jobstore-mem`), documented
in `docs/job_store_memory_measurement.md`. Added `GlobalJobStore::transaction_bytes()`
(sums `tx.total_size()` over all held templates). Two measurement methods:
1. **Deterministic test** (`a2b_job_store_memory_measurement`, primary) — seeds the store
   with full-block-sized templates (~1.8 MB each), fills to capacity 20, reads back
   `transaction_bytes()`. No node/mempool, reruns anywhere. **Result: per-template
   1.72 MB, steady-state 34.34 MB worst case** (20 *distinct* full blocks; templates are
   Arc-shared across job_ids but their tx vectors are not deduplicated).
2. **Live `info!` log** on insert (`jobs_held` / `job_store_tx_bytes`, secondary) — for a
   running node to report the *real deduped* figure, which sits below the 34 MB upper
   bound because consecutive templates reuse a `TemplateId`. **Requires a mainnet
   mempool** — regtest *and* signet are near-empty (~0 txs) and mislead; run on
   mainnet-synced bitcoind, or generate tx load on signet/testnet.

**Live run — attempted, abandoned (2026-11-30).** Tried the live measurement on an 8 GB
laptop: built IPC-enabled Core v31.0 (matches the vendored capnp schema; #664 would move
it to v32.1 but isn't merged), ran a **pruned** mainnet node (`prune=10000`). Learned the
hard way that **pruning saves disk, not IBD time** — a pruned node still does the full
download+validate from genesis. It reached only **~31% (year 2019)** over several days and
was repeatedly **OOM-killed** (8 GB, competing with Rust builds + the cache at the
`dbcache=450` ceiling). The box also hit a disk wall — but from Rust `target/` dirs
(braidpool/target 41 GB + worktree targets 23 GB), *not* bitcoin (11 GB, pruning working).
Conclusion: the live run needs a real node (SSD, assumeutxo or an already-synced mainnet),
not this laptop. Full node-ops writeup in `~/braidpoolnotespttwo/bitcoin-node-operations.md`.

**Verdict: A2b deferred** — ~34 MB worst case (realistically lower) is a nice-to-have, not
a v0.1 blocker. The deterministic test **already answers the gate**; the live log is
optional confirmation to be captured by whoever next runs a synced mainnet node. The
deterministic test stays as a regression guard on the bound. Don't build A2b
speculatively.

**When revisited, A2b rides on cmempool (#573), not `template_cache` (decided 2026-11-30).**
The earlier "cache for v0.1, cmempoold for production" framing is superseded. At v0.1
scale we simply **skip** A2b (the 34 MB doesn't warrant the plumbing). When the committed
mempool / cmempool (#573) is built, A2b becomes a near-free follow-on: the committed
mempool is already the authoritative tx source, so the job store can drop its owned tx
copies and fetch from cmempool on a block-found — getting A2b's memory win *and*
production correctness without the `template_cache` eviction/lost-block risk. So: do
**not** build the interim `template_cache` version; A2b waits for #573 and then rides on
it. Note this also makes "build A2b via cmempool now" a non-starter — cmempool/#573 is
itself blocked (mstrr roles + two-daemon architecture fork; see
`~/braidpoolnotespttwo/committed-mempool-and-coinbase.md`).

**Cache vs cmempoold:** for v0.1 the **cache is the right call** — no new dependency,
in-memory, and the eviction risk is low (cache holds 90 vs the store's 20, and a
found block is on the latest template and submitted immediately). **cmempoold is the
more *correct* answer** for the one real risk: if a found block's template was evicted,
the cache can't rebuild it → **lost block reward**; cmempoold holds the actual mempool
deterministically and can always rebuild, and the node already depends on it for
templates (the IPC cost only hits on a block-found — astronomically rare). So: **cache
for v0.1** (with a *loud* `TemplateEvicted` alert and reference-counted retention so a
template with an in-flight job is never evicted), **cmempoold as production hardening**
(Phase 3) to close the lost-block edge. cmempoold is not "better" for v0.1 — it's more
infra for a rare path — but it is the right long-term answer for never losing a block.

### A3. Miner Error Rate Tracking

**What it is:** The v0.1 goals require measuring the rate of rejected shares per
miner — stale jobs, low-difficulty submissions, invalid extranonce reuse.

**Why it matters to stratum:** Error rates are the leading indicator of Issue 5
(slow miner backpressure): a miner working on stale jobs will show high stale
share rates. This data is needed before the backpressure fix can be tuned.

**Touches:** `stratum.rs` — `mining.submit` handler; `lib.rs` — share validation
path. Counters needed: `shares_accepted`, `shares_stale`, `shares_invalid` per
connection.

### A4. Network Latency vs. Bead Time Correlation

**What it is:** v0.1 data gathering needs to correlate per-miner round-trip
latency (TCP) against the bead time window (150ms–1000ms). Miners with RTT > Tc
will structurally produce stale beads regardless of software quality.

**Why it matters to stratum:** This determines whether stratum-level latency
fixes (Issues 1–5) are the bottleneck or whether network topology is the
bottleneck. The measurement point is in stratum.

**Touches:** `stratum.rs` connection accept loop (lines ~1840–1860); record
connection timestamp and first `mining.subscribe` response time per peer addr.

---

## B. EDCA Protocol Requirements That Need Stratum Changes

### B1. Fee Amplifier F_i in Committed Metadata

**What it is:** EDCA computes payout weight using a Fee Amplifier term that
depends on transaction fees in the block template the miner worked on. This
must be committed into the coinbase so the DAG can verify the calculation
deterministically.

**Why it matters to stratum:** Stratum selects (or proxies) the block template
and constructs the coinbase. Adding F_i means stratum must pass the fee total
from the template source to the coinbase builder. If stratum ever substitutes
or modifies the transaction set, F_i becomes wrong and EDCA payouts are invalid.

**Touches:** `stratum.rs` — coinbase construction; `lib.rs` — template ingestion
from the Bitcoin node. New field needed in `JobDetails` struct.

### B2. Uniform Pool Difficulty D_bp vs. Vardiff

**What it is:** The EDCA Raw Score formula requires a single pool-wide difficulty
D_bp. The current code has a vardiff TODO in `lib.rs`. Vardiff — assigning
different difficulties to different miners — is incompatible with a uniform Raw
Score unless score normalization is added.

**Why it matters to stratum:** If vardiff is activated without score
normalization, high-hashrate miners get artificially inflated scores. The
`suggest_difficulty_done` and `channel_configured` conditions are already
commented out in `mining.configure` — activating them without the EDCA
normalization layer would silently break payouts.

**Touches:** `lib.rs` — vardiff TODO; `stratum.rs` — `mining.configure` handler
(commented-out conditions). Must stay disabled or be paired with score
normalization before enabling.

### B3. Parent Bead References in Job Metadata

**What it is:** Each bead must include hashes of the parent beads it has seen
(the DAG tip set) in its committed metadata. This is what creates the DAG
structure. The stratum job must carry the current tip set so miners can include
it in the coinbase.

**Why it matters to stratum:** Currently jobs reference a Bitcoin block template.
They need to be extended to also carry the current DAG tip hashes. This is a new
field in `mining.notify` or a Braidpool-specific extension message.

**Touches:** `stratum.rs` — `mining.notify` message construction; `JobDetails`
struct; requires a live view of the bead DAG tips from `node/src/braid/mod.rs`.

---

## C. Braid Consensus Requirements That Need Stratum Changes

### C1. Sub-Second Job Update Rate

**What it is:** Bead time Tc = 1/(λx) + a·e^(aλx) targets 150ms–1000ms. The
stratum layer must push new jobs to miners at this cadence when the DAG tip set
changes, not just when a new Bitcoin block arrives.

**Why it matters to stratum:** The current job update trigger is a new Bitcoin
block template (every ~10 minutes). For beads at 150ms intervals, stratum needs
a second trigger: new DAG tip detected → new job issued. The 1024-message channel
buffer (Issue 5) and the slow miner backpressure problem become critical at this
rate.

**Touches:** `stratum.rs` — job broadcast loop; the `MiningJobMap` capacity from
Issue 1 must be sized for bead-rate jobs (not just block-rate jobs).

### C2. Per-Bead Variable Difficulty

**What it is:** `braid_consensus.md` specifies per-bead difficulty adjustment so
the DAG maintains NB/NC ≈ 2.42. Each bead's target difficulty is computed from
the DAG's recent history, not from Bitcoin's 2-week window.

**Why it matters to stratum:** Stratum must communicate bead difficulty (separate
from Bitcoin difficulty) to miners. The `mining.set_difficulty` message needs to
carry the pool-bead difficulty, updated per new cohort. This is distinct from and
does not replace vardiff.

**Touches:** `stratum.rs` — `set_difficulty` send path; needs a bead-difficulty
source from the consensus layer.

### C3. `clean_jobs` Timing Tied to Cohort Cuts

**What it is:** In standard stratum, `clean_jobs=true` means "abandon all
previous jobs, they're stale." In Braidpool, a graph cut (cohort boundary) is
the natural moment to set `clean_jobs=true` — all prior beads are now finalized.

**Why it matters to stratum:** If `clean_jobs=true` is sent too early (before a
cut) or too late (many cohorts later), miners waste time on jobs that are either
orphaned or already settled. The Issue 5 fix (slow miner handling on full buffer)
already notes that the next send should use `clean_jobs=true` — this needs to
be coordinated with cohort boundaries.

**Touches:** `stratum.rs` — `mining.notify` `clean_jobs` flag; requires a signal
from `node/src/braid/mod.rs` when a graph cut is confirmed.

---

## D. Longer-Term / Post v0.1 Items

### D1. Stratum V2 Proxy Compatibility

**What it is:** Stratum V2 uses binary framing and noise protocol encryption.
Existing large farms will proxy SV2 → SV1. Braidpool's SV1 layer must handle
proxied connections where `mining.subscribe` arrives with proxy-injected
extranonce1 values rather than the AtomicU32 counter from PR #472.

**Why it matters to stratum:** The extranonce1 uniqueness guarantee (PR #472)
breaks if a proxy assigns its own extranonce1 and the pool accepts it without
collision detection. A proxy-awareness mode is needed.

**Touches:** `stratum.rs` — `mining.subscribe` handler; extranonce1 assignment
logic.

### D2. Transaction Selection Handoff

**What it is:** `general_considerations.md` notes that in the full protocol,
miners (not the pool) select transactions. Stratum V2's `SetCustomMiningJob`
message is designed for this. The current implementation has the pool doing
template selection and passing it down.

**Why it matters to stratum:** The Fee Amplifier F_i (item B1) depends on which
transactions are in the block. If transaction selection moves to miners, stratum
must accept and validate miner-proposed templates rather than issuing them.

**Touches:** `stratum.rs` — template ingestion; `lib.rs` — job construction.
This is a near-complete redesign of the job flow and belongs post-v0.1.

### D3. Sub-Pool Coordination

**What it is:** Braidpool's architecture allows sub-pools that batch miners
behind a single identity. Each sub-pool would run its own stratum layer and
appear as one large miner to the main pool.

**Why it matters to stratum:** The connection limit (Issue 3, `MAX_DOWNSTREAM_CONNECTIONS`)
and the extranonce1 space (64-bit after PR #475) must be designed with sub-pool
aggregation in mind — a sub-pool does not exhaust one extranonce1 slot per
end-miner.

**Touches:** `stratum.rs` — connection accept loop; extranonce1 assignment
(PR #472 mechanism).
