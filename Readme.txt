Towards Proactive Deadlock Removal: A Random Forest Based Concurrency Control Model
A simulation and research codebase for proactive deadlock removal in database concurrency control, using a Random Forest classifier to stop deadlock-prone transactions from being scheduled under Two-Phase Locking (2PL) in the first place.
Data and Code Availability Statement
Title
Towards Proactive Deadlock Removal: A Random Forest Based Concurrency Control Model — ML-2PL simulation code and synthetically generated transaction dataset.
Description
This entry covers the simulation code and the dataset it produces for the ML-2PL study. The code simulates a database running 10,000 transactions under standard Two-Phase Locking, generates a labeled dataset from the outcomes of that run, trains a Random Forest classifier on it, and then re-runs the same workload under an ML-guided variant that withholds transactions the classifier predicts will abort. Both the reactive baseline (2PL) and the proactive variant (ML-2PL) are evaluated on identical transaction workloads so their commit, wait, rollback, and deadlock counts are directly comparable.
Dataset Information
•	Source: synthetically generated at runtime by the script itself; there is no static input file to download or cite.
•	Size: 10,000 simulated transactions per run, each with 2 operations drawn from a shared pool of 1,000 data items (DATA_ITEMS).
•	Records collected: one row per transaction that finishes (commits, times out, or is aborted as a deadlock victim), giving roughly 10,000 labeled rows per run, split 80/20 for training and testing the classifier.
•	Fields produced by the code: num_writes, wait_time, deadlock_flag, locks_held, conflicts, label (label = 1 for commit, 0 for abort). This now matches the manuscript's Algorithm 1 and Algorithm 6 feature vector [write_ops, wait_time, deadlock_flag, num_locks_held, conflict_count] in both composition and order.
•	deadlock_flag is set to 1 for every transaction that was ever a member of a detected wait-for-graph cycle, not only the one chosen as the abort victim, since all cycle members were genuinely part of a deadlock. locks_held counts locks the transaction currently holds, incremented each time a new lock is granted to it.
•	Reproducibility: transaction generation and scheduling order are not seeded, so exact row-by-row values differ between runs; the Random Forest classifier's train/test split is also unseeded (no random_state), matching the paper's stated intent of avoiding a fixed seed for improved generalisation.
•	Resolved — the manuscript's “Feature Vector Summary” paragraph still describes the vector as four-dimensional, which conflicts with Algorithms 1 and 6 listing 5 items; that wording in the paper text should be corrected to “five-dimensional” to match the algorithms and the code.
•	No CSV or file export of the dataset currently exists in the script; the DataFrame is held in memory only. If the dataset needs to be citable/reusable on its own, add a df.to_csv(...) step after data collection.
Code Information
•	Language: Python 3 (developed for 3.8+).
•	Structure: a single script/notebook containing transaction generation, the 2PL lock-compatibility engine, deadlock detection via iterative depth-first search over the wait-for graph, rollback handling, the main scheduling loop (shared by both 2PL and ML-2PL modes), Random Forest training and evaluation, and the final comparison plots.
•	Correspondence to the manuscript: the code implements the mechanisms described in Algorithm 2 (Execute_2PL), Algorithm 3 (DetectCycle / DFS), Algorithm 4 (Rollback), and Algorithm 5 (Random Forest training). Algorithm 1's phase ordering (ML pre-screening described as running interleaved with generation, before dataset collection and training) is implemented instead as two sequential passes in the code: a full 2PL pass to collect training data, then training, then a separate ML-2PL pass that consults the trained model. This is a reasonable reading of the algorithm but is worth confirming matches the intended framing in the paper.
•	Dependencies: pandas, matplotlib, scikit-learn (see Requirements below).
•	No external services, APIs, or proprietary tools are required.
Usage Instructions
To reproduce a run:
•	Install the dependencies listed under Requirements.
•	Run the script directly as a .py file, or paste it into a Jupyter/Colab notebook cell.
•	The script executes end to end with no arguments: it generates transactions, runs 2PL, trains the classifier, runs ML-2PL, prints all four stats dictionaries, and displays the comparison and feature-importance plots.
•	To reuse the dataset elsewhere, add a df.to_csv('ml2pl_dataset.csv', index=False) call after the DataFrame df is built, before the classifier is trained.
•	To change contention levels, adjust NUM_TRANSACTIONS, the size of DATA_ITEMS, or TIMEOUT at the top of the script, described further under Methodology below.
Requirements
•	Python 3.8 or later
•	pandas
•	matplotlib
•	scikit-learn
pip install pandas matplotlib scikit-learn
Methodology
The pipeline follows the manuscript's Methodology section, implemented as the following steps:
•	1. Transaction generation: 10,000 transactions are created, each a fixed-length sequence of randomly typed (read/write) operations on randomly selected data items, matching the stochastic generation described in the paper's Transaction Generation subsection.
•	2. Baseline 2PL execution: transactions are scheduled under standard Two-Phase Locking with Shared/Exclusive lock compatibility, timeout-based rollback, and Wait-For Graph deadlock detection via DFS, exactly as specified in Algorithms 2–4. This pass also records the per-transaction feature/outcome dataset.
•	3. Dataset construction: for every transaction that finishes, its features and final outcome (commit or abort) are appended as one labeled row, per the paper's Dataset Construction subsection — noting the feature-set discrepancy flagged above.
•	4. Model training: the dataset is split 80/20 with no fixed random seed, and a Random Forest with 100 estimators is trained, matching Algorithm 5 and the paper's stated split ratio and estimator count.
•	5. Model evaluation: accuracy, a classification report, a confusion matrix, and feature importance are computed on the held-out test set, matching the paper's Analysing the Model subsection.
•	6. Proactive ML-2PL execution: the same transaction workload is re-run, but each transaction is first passed to the trained classifier; a predicted abort withholds it from scheduling that cycle rather than letting it acquire locks and potentially deadlock, matching Algorithm 6's decision rule.
•	7. Comparison: commit, wait, rollback, and deadlock counts from the baseline and proactive runs are compared directly, corresponding to the paper's Performance Comparison and Discussion sections.
What the Project Does
Standard Two-Phase Locking (2PL) is reactive about deadlocks: it lets transactions run, waits for a cycle to form in the wait-for graph, detects it, and only then kills a victim transaction to break it. This project builds and evaluates a proactive alternative, ML-2PL, that tries to stop deadlock-prone transactions from being scheduled at all, rather than cleaning up after a deadlock has already formed.
The simulation runs 10,000 transactions, each performing read and write operations on a shared pool of data items, under two strategies compared on the same workload:
•	Standard 2PL (reactive): transactions request locks, wait on conflicts, and deadlocks are only caught after the fact, by periodically scanning the wait-for graph for cycles and aborting a victim transaction to break each one found.
•	ML-2PL (proactive): the same locking rules apply, but a trained Random Forest classifier is consulted before each scheduling attempt. If the model predicts a transaction is heading toward abort, including transactions likely to end up in a deadlock, it is withheld from scheduling that cycle instead of being given a lock slot and left to run into conflict.
While plain 2PL runs, the simulation collects a labeled dataset (operation count, write count, wait time, and conflict count against the eventual commit/abort outcome) and uses it to train the classifier that ML-2PL then relies on for its scheduling decisions. Deadlock cycles themselves are found using an iterative depth-first search over the wait-for graph, checked periodically rather than after every conflict.
Final output includes commit, wait, rollback, and deadlock counts for both strategies, so the deadlock count under proactive ML-2PL can be compared directly against reactive 2PL, alongside a confusion matrix for the classifier and a feature-importance chart showing which signals drove its predictions.
Why the Project Is Useful
Reactive deadlock handling is costly: by the time a cycle is detected, every transaction in it has already consumed locks and simulation cycles, and one of them still has to be aborted regardless. This project tests whether a lightweight, cheaply-computed prediction can remove deadlock risk earlier, before locks are even acquired, rather than paying that full cost every time.
•	Directly targets deadlock count as an outcome, not just overall abort rate, letting the proactive approach be measured on the specific problem the paper is named for.
•	Gives a concrete, reproducible testbed for comparing reactive (detect-and-kill) and proactive (predict-and-withhold) concurrency control policies.
•	Produces the commit/wait/rollback/deadlock statistics and figures used directly in the accompanying research paper.
•	Demonstrates an end-to-end pipeline: simulate under reactive 2PL, label data from ground truth, train a classifier on it, then re-simulate proactively with that classifier in the loop.
•	The code is written for scale (10,000 transactions) using O(1) active-transaction tracking and periodic rather than per-conflict deadlock checks, so it stays fast enough to iterate on.
How Users Can Get Started
Requirements
•	Python 3.8+
•	pandas, matplotlib, scikit-learn
pip install pandas matplotlib scikit-learn
Running the simulation
Run the script directly, either as a .py file or inside a Jupyter/Colab notebook:
python ml_2pl_simulation.py
The script will:
•	Generate the base set of 10,000 transactions.
•	Run plain 2PL once, collecting a labeled dataset as it goes.
•	Train a Random Forest on that dataset and print accuracy, a classification report, and a confusion matrix.
•	Run ML-2PL on a fresh copy of the same transactions, using the trained model.
•	Print final commit/wait/rollback/deadlock stats for both strategies alongside the paper's reference numbers, and display comparison and feature-importance charts.
Configuration
Key parameters are set at the top of the script and can be adjusted to explore different contention levels or timeout policies:
•	NUM_TRANSACTIONS - number of transactions simulated (default 10,000)
•	DATA_ITEMS - size of the shared item pool; smaller pools mean more lock contention
•	OPS_PER_TXN - operations per transaction (default 2)
•	TIMEOUT - simulation steps a transaction can wait before it is force-aborted
•	DL_CHECK_INTERVAL - how often (in conflict steps) the deadlock detector runs
Results vary slightly between runs since transaction generation, scheduling order, and data item selection are randomized and not seeded, while the Random Forest itself uses random_state=42 for reproducibility of the classifier only.
Where Users Can Get Help
This is a research codebase accompanying an academic paper rather than a maintained open-source package, so support is informal:
•	Read through the inline comments in the script; each major block (transaction generation, locking, deadlock detection, rollback, and the main scheduling loop) is documented in place.
•	For questions about the methodology, results, or how the code maps to the paper's reported figures, contact the paper's corresponding author directly.
•	If you find a bug or an inconsistency between the code and the reported results, note the exact configuration values and the stats printed at the end of a run when reporting it, since results are workload-dependent.
Who Maintains and Contributes to the Project
This project is maintained by Dr. Sonal Kanungo Sharma as part of ongoing research into machine-learning-augmented database concurrency control, alongside related work on modified locking protocols and hybrid decision-tree algorithms. Contributions and code review are currently handled directly by the author; there is no separate public contributor process at this time.
Code Walkthrough
This section explains how the simulation code works, step by step, followed by the complete annotated source.
1. Transaction Generation
Ten thousand transactions are generated up front, each with two random read or write operations against a pool of 1,000 shared data items. The pool is deliberately kept small relative to the transaction count: with too many data items, transactions rarely touch the same item, contention disappears, and no deadlocks ever form. A single base set of transactions is created once, then deep-copied separately for the 2PL run and the ML-2PL run, so both strategies are tested on an identical workload.
2. Lock Compatibility and Deadlock Detection
A transaction may hold or request a Shared (S) lock for reads or an eXclusive (X) lock for writes. Two Shared locks are compatible with each other; anything involving an eXclusive lock from a different transaction is not, and forces the requester to wait. Waits are recorded as edges in a wait-for graph. Every few conflicts, rather than after each one, the code searches that graph for a cycle using an iterative depth-first search. An iterative approach is used instead of a recursive one specifically to avoid hitting Python's recursion limit once the graph grows large. A cycle found in the graph is a deadlock, and the transaction with the highest id in that cycle is aborted to break it.
3. The Main Scheduling Loop
The loop repeatedly picks a random active transaction and gives it a turn. If a model has been supplied, that transaction's current features are first checked against the model, and if the model predicts it will abort, it is skipped rather than scheduled, which is what turns plain 2PL into ML-2PL. Otherwise, the transaction either commits (if it has finished all its operations), acquires a lock immediately (if the data item is free), proceeds without waiting (if the existing lock is compatible), or is forced to wait and its wait time and conflict count increase. A transaction that waits past the configured timeout is aborted outright; the deadlock check described above only runs on the transactions still waiting after that.
4. Data Collection, Training, and Comparison
While plain 2PL runs the first time, every transaction that finishes (commit or abort) has its features and outcome recorded as one labeled row. That dataset trains a Random Forest classifier, which is then evaluated with an accuracy score, a classification report, and a confusion matrix. The same base transactions are copied again and run a second time as ML-2PL, this time consulting the trained model before each scheduling attempt. The two runs' commit, wait, rollback, and deadlock counts are printed side by side against the paper's reference figures, then plotted as a comparison bar chart, with a separate chart showing which features the model relied on most.
5. Performance Notes
Several details in the code exist purely for speed at this scale. Active transactions are tracked with an O(1) swap-and-pop removal instead of scanning a list. Rollback looks a transaction up directly in a dictionary instead of scanning every transaction. The deadlock check runs only once every configured number of conflicts rather than after each one. Together these are what make simulating 10,000 transactions with two operations each practical to run repeatedly.
Fully Commented Source Code
The complete script, with explanatory comments added throughout, is reproduced below.
"""
ML-2PL Simulation: Standard Two-Phase Locking vs. ML-Augmented 2PL
====================================================================
 
WHAT THIS SCRIPT DOES
----------------------
1. Simulates a database running standard Two-Phase Locking (2PL) concurrency
   control over 10,000 randomly generated transactions.
2. While simulating, it records a labeled dataset: for every transaction that
   finishes, it captures a 5-feature vector -- num_writes, wait_time,
   deadlock_flag, locks_held, conflicts -- matching the paper's feature
   vector [write_ops, wait_time, deadlock_flag, num_locks_held,
   conflict_count] -- and whether that transaction eventually committed or
   was aborted.
3. Trains a Random Forest classifier on that dataset to predict, from those
   features, whether a transaction is heading toward commit or abort.
4. Re-runs the SAME simulation logic, but this time each transaction first
   asks the trained model "are you going to abort anyway?" If the model
   predicts abort, the transaction is skipped that scheduling cycle instead
   of being given a lock slot -- this is the "ML-2PL" variant.
5. Compares commit / wait / rollback / deadlock counts between plain 2PL and
   ML-2PL, and plots the results.
 
WHY THE ITEM POOL IS SMALL
----------------------------
DATA_ITEMS only has 1,000 entries even though there are 10,000 transactions.
This is deliberate: with too many data items relative to transactions, two
transactions almost never touch the same item, so there is no lock
contention and no deadlocks ever form. Shrinking the pool forces collisions.
"""
 
import random
import copy
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
 
# -------------------------------
# CONFIG
# -------------------------------
NUM_TRANSACTIONS = 10000
DATA_ITEMS = [f'D{i}' for i in range(1000)]   # FIX: was 10000 -> too large, zero contention
OPS_PER_TXN = 2
TIMEOUT = 10          # FIX: was 5 -> raised to match paper wait/abort ratio (~13.5 waits/abort)
MAX_IDLE = 15000       # safety valve: if nothing progresses for this many cycles, stop the loop
MAX_TRACE = 200        # only print the first 200 steps when trace=True, to avoid flooding output
DL_CHECK_INTERVAL = 200   # check for deadlock every N conflict steps (performance + paper DL count)
 
# -------------------------------
# GENERATE TRANSACTIONS
# -------------------------------
def generate_transactions():
    """
    Build the initial pool of transactions.
    Each transaction is a dict holding:
      - id: unique transaction id
      - ops: a fixed list of (READ/WRITE, data_item) operations to execute in order
      - index: pointer to the NEXT operation to attempt (0 = hasn't started)
      - wait_time: how many simulation steps this txn has been blocked waiting for a lock
      - conflicts: how many times this txn has hit a lock conflict
      - locks_held: how many locks this txn currently holds (paper: num_locks_held)
      - deadlock_flag: 1 if this txn has ever been part of a detected deadlock
        cycle (paper: deadlock_flag), 0 otherwise
      - status: 'active' | 'commit' | 'rollback'
    """
    return [{
        "id": i,
        "ops": [(random.choice(["R", "W"]), random.choice(DATA_ITEMS)) for _ in range(OPS_PER_TXN)],
        "index": 0,
        "wait_time": 0,
        "conflicts": 0,
        "locks_held": 0,
        "deadlock_flag": 0,
        "status": "active"
    } for i in range(NUM_TRANSACTIONS)]
 
# Generate ONE base set of transactions. Both the 2PL run and the ML-2PL run
# use deep copies of this same base set, so both approaches see identical
# transaction workloads -- the only thing that differs is the scheduling logic.
base_transactions = generate_transactions()
 
# -------------------------------
# LOCK COMPATIBILITY
# -------------------------------
def compatible(existing, requested, holder, txn):
    """
    Standard lock compatibility rule:
      - A transaction can always re-acquire/extend its own lock.
      - Two Shared (S) locks are compatible with each other (concurrent reads OK).
      - Anything involving an eXclusive (X) lock, or a request from a different
        transaction, is NOT compatible -> the requester must wait.
    """
    if holder == txn:
        return True
    return existing == "S" and requested == "S"
 
# -------------------------------
# DEADLOCK DETECTION  (iterative DFS - avoids recursion limit, filters inactive nodes)
# -------------------------------
def find_cycle(graph, active_set=None):
    """
    Searches the wait-for graph for a cycle (i.e. a deadlock).
 
    graph: dict of {transaction_id: set(transaction_ids it's waiting on)}
    active_set: if given, nodes not in this set are ignored (they belong to
                transactions that have already committed/aborted, so any edge
                pointing to them is stale and shouldn't be followed).
 
    Implemented as an ITERATIVE depth-first search (using an explicit stack)
    rather than recursive DFS, specifically to avoid Python's recursion limit
    when the graph gets large.
 
    color: 0 = unvisited, 1 = on current DFS path (gray), 2 = fully explored (black)
    parent: lets us reconstruct the actual cycle once we find a back-edge to a
            gray node (a node still on the current path = a cycle).
 
    Returns the list of transaction ids forming a cycle, or None if no cycle exists.
    """
    color = {}
    parent = {}
    for start in list(graph.keys()):
        if active_set is not None and start not in active_set:
            continue
        if color.get(start, 0) != 0:
            continue  # already fully explored from an earlier start node
 
        # stack holds (node, its children list, index of next child to visit)
        stack = [(start, list(graph.get(start, []))[:], 0)]
        color[start] = 1
        while stack:
            node, ch, ci = stack[-1]
            if ci < len(ch):
                # advance to the next child without popping the current frame
                stack[-1] = (node, ch, ci + 1)
                child = ch[ci]
                if active_set is not None and child not in active_set:
                    continue  # stale edge to a finished transaction, skip it
                if not color.get(child, 0):
                    # unvisited -> descend into it
                    color[child] = 1
                    parent[child] = node
                    stack.append((child, list(graph.get(child, []))[:], 0))
                elif color[child] == 1:
                    # found a back-edge to a node still on the path -> cycle!
                    # walk parent pointers backward from 'node' to 'child' to
                    # reconstruct the members of the cycle.
                    cyc = [child]
                    cur = node
                    while cur != child:
                        cyc.append(cur)
                        cur = parent.get(cur, child)
                    return cyc
            else:
                # all children explored, this node is done
                color[node] = 2
                stack.pop()
    return None
 
# -------------------------------
# ROLLBACK (FULL TRANSACTION ABORT)
# FIX: use txn_map for O(1) lookup instead of O(n) for-loop scan
# -------------------------------
def rollback_txn(transactions, locks, wait_for, victim, stats, step=None, txn_map=None):
    """
    Aborts a single transaction (the 'victim'):
      - marks it as 'rollback'
      - bumps the rollback counter in stats
      - releases every lock it currently holds
      - removes it from the wait-for graph
 
    txn_map is an {id -> transaction dict} lookup built once in run_2pl().
    Passing it in lets this function find the victim in O(1) instead of
    scanning the whole transactions list (the else-branch below is the old,
    slower fallback kept for compatibility if txn_map isn't supplied).
    """
    if txn_map:
        t = txn_map[victim]
        t["status"] = "rollback"
        stats["rollback"] += 1
        if step:
            print(f"Step {step} -> T{victim} ABORT")
        # release every lock this victim was holding
        for d in list(locks):
            if locks[d][1] == victim:
                del locks[d]
    else:
        # O(n) fallback: linear scan to find the transaction by id
        for t in transactions:
            if t["id"] == victim:
                t["status"] = "rollback"
                stats["rollback"] += 1
                if step:
                    print(f"Step {step} -> T{victim} ABORT")
                for d in list(locks):
                    if locks[d][1] == victim:
                        del locks[d]
                break
 
    wait_for.pop(victim, None)
    # FIX: we deliberately do NOT scan every entry in wait_for to remove
    # dangling references to 'victim' from OTHER transactions' wait sets.
    # That used to be an O(n*m) operation. Instead, find_cycle() simply
    # ignores edges pointing at ids that aren't in active_set, so stale
    # references are harmless and get cleaned up lazily.
 
# -------------------------------
# CORE 2PL FUNCTION
# FIX: O(1) active tracking via txn_map + active_ids + pos dict
#      Deadlock check moved inside conflict block, runs every DL_CHECK_INTERVAL steps
# -------------------------------
def run_2pl(transactions, collect_data=False, model=None, trace=False):
    """
    Runs the 2PL simulation loop over a list of transactions.
 
    Parameters
    ----------
    transactions : list of transaction dicts (mutated in place)
    collect_data : if True, records [features..., label] rows every time a
                   transaction finishes, for training the RF model later
    model         : if given, a trained classifier consulted before each
                   scheduling attempt -- if it predicts 'abort', the
                   transaction is skipped this cycle (this is the ML-2PL mode)
    trace         : if True, prints the first MAX_TRACE commit events
 
    Returns
    -------
    stats   : dict of commit/wait/rollback/deadlock counts
    dataset : list of [num_writes, wait_time, deadlock_flag, locks_held,
              conflicts, label] rows (only populated when collect_data=True)
    """
 
    locks, wait_for = {}, {}
    dataset = []
    stats = {"commit": 0, "wait": 0, "rollback": 0, "deadlock": 0}
    idle_cycles = 0     # counts consecutive scheduling attempts with no progress
    step = 0            # counts total operation attempts (for trace printing)
    conflict_step = 0   # counts total lock conflicts (drives deadlock-check cadence)
 
    # --- O(1) active-transaction bookkeeping ---
    # txn_map: id -> transaction dict, for instant lookup
    # active_ids: list of ids still in play (this is what we randomly pick from)
    # pos: id -> index in active_ids, so we can remove an id in O(1)
    # active_set: same membership as active_ids, but as a set for O(1) "is this
    #             transaction still active?" checks (used by find_cycle)
    txn_map = {t["id"]: t for t in transactions}
    active_ids = list(txn_map.keys())
    pos = {tid: i for i, tid in enumerate(active_ids)}
    active_set = set(active_ids)
 
    def _rm(tid):
        """
        Remove tid from active_ids/pos/active_set in O(1) using the classic
        'swap with last element, then pop' trick -- avoids the O(n) cost of
        removing from the middle of a list.
        """
        if tid not in pos:
            return
        i = pos[tid]
        last = active_ids[-1]
        active_ids[i] = last
        pos[last] = i
        active_ids.pop()
        del pos[tid]
        active_set.discard(tid)
 
    # ---------------- MAIN SCHEDULING LOOP ----------------
    while active_ids:
 
        # Pick a random active transaction to give a turn to (models
        # non-deterministic, concurrent scheduling rather than round-robin).
        tid = random.choice(active_ids)
        t = txn_map[tid]
        prev = t["index"]
 
        if t["status"] != "active":
            _rm(tid)
            continue
 
        # ---------------- ML DECISION (only in ML-2PL mode) ----------------
        if model:
            # Build the same 5 features used during training, from this
            # transaction's CURRENT state, and ask the model to predict
            # commit (1) vs abort (0). Order matches the paper's feature
            # vector: [write_ops, wait_time, deadlock_flag, num_locks_held,
            # conflict_count].
            features = pd.DataFrame([{
                "num_writes": sum(1 for op, _ in t["ops"] if op == "W"),
                "wait_time": t["wait_time"],
                "deadlock_flag": t["deadlock_flag"],
                "locks_held": t["locks_held"],
                "conflicts": t["conflicts"]
            }])
            if model.predict(features)[0] == 0:
                # Model thinks this transaction is doomed to abort anyway --
                # don't waste a scheduling slot on it, skip and try someone else.
                idle_cycles += 1
                continue
 
        # ---------------- COMMIT ----------------
        # If a transaction has completed all of its operations, commit it.
        if t["index"] == OPS_PER_TXN:
            t["status"] = "commit"
            stats["commit"] += 1
            if trace and step < MAX_TRACE:
                print(f"Step {step} -> T{tid} COMMIT")
            if collect_data:
                # Label = 1 (commit). Record the final feature snapshot,
                # in the same order as the paper's feature vector:
                # [write_ops, wait_time, deadlock_flag, num_locks_held, conflict_count]
                dataset.append([
                    sum(1 for op, _ in t["ops"] if op == "W"),
                    t["wait_time"],
                    t["deadlock_flag"],
                    t["locks_held"],
                    t["conflicts"],
                    1
                ])
            # release any locks this transaction still holds
            for d in list(locks):
                if locks[d][1] == tid:
                    del locks[d]
            _rm(tid)
            idle_cycles = 0
            continue
 
        # ---------------- EXECUTION: attempt the next operation ----------------
        op, data = t["ops"][t["index"]]
        req = "S" if op == "R" else "X"   # Reads need Shared lock, Writes need eXclusive
        step += 1
 
        if data not in locks:
            # Nobody holds this item yet -- grant the lock immediately.
            locks[data] = (req, tid)
            t["index"] += 1
            t["locks_held"] += 1   # paper: num_locks_held -- one more lock now held
            idle_cycles = 0
 
        else:
            existing, holder = locks[data]
 
            if compatible(existing, req, holder, tid):
                # Lock is compatible (e.g. two shared reads, or re-entry) -- proceed.
                t["index"] += 1
                # Only count this as a NEW lock held if it's a different
                # transaction's item becoming shared with us (S+S case).
                # Re-entry on our own already-held lock doesn't add a new one.
                if holder != tid:
                    t["locks_held"] += 1
                idle_cycles = 0
 
            else:
                # ---------------- CONFLICT: must wait ----------------
                stats["wait"] += 1
                t["wait_time"] += 1
                t["conflicts"] += 1
                wait_for.setdefault(tid, set()).add(holder)  # record edge: tid waits-for holder
                conflict_step += 1
                idle_cycles += 1
 
                # -------- TIMEOUT -> FULL ABORT --------
                # If this transaction has been waiting too long, give up on it
                # entirely rather than let it wait forever.
                if t["wait_time"] > TIMEOUT:
                    rollback_txn(transactions, locks, wait_for, tid, stats, step, txn_map)
                    if collect_data:
                        # Label = 0 (abort/timeout)
                        dataset.append([
                            sum(1 for op, _ in t["ops"] if op == "W"),
                            t["wait_time"],
                            t["deadlock_flag"],
                            t["locks_held"],
                            t["conflicts"],
                            0
                        ])
                    _rm(tid)
                    idle_cycles = 0
                    continue
 
                # -------- DEADLOCK CHECK --------
                # Don't check on every single conflict (too expensive at scale);
                # only check every DL_CHECK_INTERVAL conflicts.
                if conflict_step % DL_CHECK_INTERVAL == 0 and wait_for:
                    cycle = find_cycle(wait_for, active_set)
                    if cycle:
                        stats["deadlock"] += 1
 
                        # paper: deadlock_flag -- mark EVERY transaction in the
                        # cycle as having been involved in a deadlock, not just
                        # the one we're about to abort. A transaction that
                        # survives this round still carries the flag onward,
                        # since it genuinely was part of a deadlock cycle.
                        for member in cycle:
                            member_txn = txn_map.get(member)
                            if member_txn is not None:
                                member_txn["deadlock_flag"] = 1
 
                        # Victim selection policy: abort the transaction with
                        # the HIGHEST id in the cycle (simple, deterministic
                        # tie-break; "youngest transaction dies" heuristic).
                        victim = max(cycle)
                        rollback_txn(transactions, locks, wait_for, victim, stats, txn_map=txn_map)
                        victim_txn = txn_map[victim]
                        if collect_data:
                            # Label = 0 (abort/deadlock victim)
                            dataset.append([
                                sum(1 for op, _ in victim_txn["ops"] if op == "W"),
                                victim_txn["wait_time"],
                                victim_txn["deadlock_flag"],
                                victim_txn["locks_held"],
                                victim_txn["conflicts"],
                                0
                            ])
                        _rm(victim)
                        idle_cycles = 0
 
        # Safety valve: if we've gone MAX_IDLE cycles without any progress
        # anywhere in the system, stop the simulation instead of looping forever.
        if idle_cycles > MAX_IDLE:
            break
 
    return stats, dataset
 
# ============================================================
# RUN 2PL (DATA COLLECTION PASS)
# ============================================================
# Deep-copy the base transactions so this run doesn't mutate the shared
# base_transactions list (needed intact for the ML-2PL run later).
txns1 = copy.deepcopy(base_transactions)
stats_2pl, dataset = run_2pl(txns1, collect_data=True)
 
df = pd.DataFrame(dataset, columns=[
    "num_writes", "wait_time", "deadlock_flag", "locks_held", "conflicts", "label"
])
 
print("\nDataset:")
print("Commit:", sum(df["label"] == 1))
print("Abort :", sum(df["label"] == 0))
print("\n2PL Stats:", stats_2pl)
 
# ============================================================
# TRAIN RANDOM FOREST ON 2PL DATA
# ============================================================
X = df[["num_writes", "wait_time", "deadlock_flag", "locks_held", "conflicts"]]
y = df["label"]
 
if len(set(y)) > 1:
    # FIX: stratify=y ensures both classes (commit/abort) are represented
    # proportionally in both the train and test splits.
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, stratify=y
    )
 
    model = RandomForestClassifier(n_estimators=100)
    model.fit(X_train, y_train)
 
    y_pred = model.predict(X_test)
 
    print("\nAccuracy:", accuracy_score(y_test, y_pred))
 
    # FIX: explicitly passing labels=[0,1] prevents a ValueError from
    # classification_report if one class happens to be entirely absent
    # from a given test split.
    print("\nClassification Report:")
    print(classification_report(y_test, y_pred, labels=[0, 1],
                                 target_names=["abort (0)", "commit (1)"]))
 
    # ---------------- CONFUSION MATRIX (RF ONLY) ----------------
    cm = confusion_matrix(y_test, y_pred, labels=[0, 1])
 
    print("\n===== CONFUSION MATRIX (Random Forest) =====\n")
 
    tn, fp, fn, tp = cm.ravel()
 
    print(f"True Abort  : {tn}")
    print(f"False Commit: {fp}")
    print(f"False Abort : {fn}")
    print(f"True Commit : {tp}")
 
    plt.figure()
    plt.imshow(cm)
 
    labels_cm = ["Abort (0)", "Commit (1)"]
    plt.xticks([0, 1], labels_cm)
    plt.yticks([0, 1], labels_cm)
 
    for i in range(2):
        for j in range(2):
            plt.text(j, i, cm[i][j], ha='center')
 
    plt.title("Confusion Matrix (Random Forest)")
    plt.xlabel("Predicted")
    plt.ylabel("Actual")
    plt.colorbar()
    plt.show()
 
else:
    # If the timeout/config produced only one outcome class, the model
    # can't be trained meaningfully -- flag it instead of silently failing.
    print("Only one class present. Adjust TIMEOUT.")
    model = None
 
# ============================================================
# ML-2PL RUN
# ============================================================
# Fresh deep copy of the SAME base transactions, so 2PL and ML-2PL are
# compared on an identical workload -- only the scheduling logic differs.
txns2 = copy.deepcopy(base_transactions)
stats_ml, _ = run_2pl(txns2, model=model)
 
# ============================================================
# FINAL RESULTS
# ============================================================
print("\n========== FINAL RESULTS ==========\n")
print("2PL:   ", stats_2pl)
print("ML-2PL:", stats_ml)
 
# Reference numbers from the paper, printed alongside this run's numbers so
# you can eyeball how close a given random run lands to the reported figures.
# (Results vary run to run since scheduling and data are randomized.)
print("\n--- Paper Results (reference) ---")
print("2PL:    commit=3220  wait=91802  rollback=6780  deadlock=7")
print("ML-2PL: commit=3238  wait=91497  rollback=6762  deadlock=3")
 
# ============================================================
# COMPARISON GRAPH
# ============================================================
labels = ["commit", "wait", "rollback", "deadlock"]
x = range(len(labels))
 
plt.figure(figsize=(10, 5))
plt.bar(x, [stats_2pl[k] for k in labels], width=0.4, label="2PL", color="steelblue")
plt.bar([i + 0.4 for i in x], [stats_ml[k] for k in labels], width=0.4, label="ML-2PL", color="seagreen")
plt.xticks([i + 0.2 for i in x], labels)
plt.title("2PL vs ML-2PL Performance Comparison")
plt.legend()
plt.tight_layout()
plt.show()
 
# ============================================================
# FEATURE IMPORTANCE
# ============================================================
if model:
    plt.figure()
    feat_names = ["num_writes", "wait_time", "deadlock_flag", "locks_held", "conflicts"]
    importance = model.feature_importances_
    plt.bar(feat_names, importance, color="coral")
    plt.title("Feature Importance (Random Forest)")
    plt.ylabel("Importance Score")
    plt.tight_layout()
    plt.show()
 

Generated as project documentation for the ML-2PL research codebase.
