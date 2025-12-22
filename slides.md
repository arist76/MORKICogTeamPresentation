---
theme: seriph
background: https://source.unsplash.com/featured/?technology,abstract
class: text-center
highlighter: shiki
lineNumbers: true
drawings:
  enabled: true
---

# Weighted Atom Sweeps (WAS)
### Efficient Background Processing in Large Knowledge Graphs
<br>
Ben Goertzel's Concept  |  Rust Implementation  |  High-Performance AI

---

# The Core Concept: Why WAS?

<v-clicks>

In a massive **Atomspace**, background tasks (forgetting, caching, spreading activation) shouldn't be a linear crawl.
    
</v-clicks>

<v-clicks>
    
- **Selective Attention**: Visit "important" Atoms more frequently.
- **The Weight $w(a)$**: Every Atom has a significance value.
- **Sampling, Not Iterating**: Instead of a list, we treat the database as a distribution.
   
</v-clicks>

<v-clicks>
    
**Common Use Cases:**
    
</v-clicks>

<v-clicks>
    
- **Importance Decay**: Modeling "forgetting" by reducing Short-Term Importance (STI).
- **Spreading Activation (ECAN)**: Moving "energy" through the graph.
- **Cache Management**: Identifying stale data for eviction.

</v-clicks>

---

# The PathMap as a Sampling Tree

<v-clicks>

A **PathMap** is a "trie" (a prefix tree). Ben Goertzel(hi 👋 ben) suggests adding a single 64-bit counter to every branch (node) in this tree.

</v-clicks>

<v-clicks>
    
- **The Weight**: Each node v stores the sum of all weights in its entire sub tree:

    $$\text{agg } w(v) = \sum_{a \in \text{subtree}(v)} w(a)$$

- **The Benefit:** To find an Atom to process, you don't have to search the whole database. You start at the root and "roll the dice." By looking at the aggregate weights of the children, you can quickly navigate down the branch that contains the most "weight" or interest.
    
</v-clicks>

<v-clicks>
    
WAS has two main components:
- Traversal engines
- Transformation operations

</v-clicks>


---
layout: center
text-align: center
---

# Traversal Engines 
### How We Sample

---

# Weighted Random Walk

<v-clicks>

Imagine the **PathMap** as a tree where every leaf is an Atom. Each branch (node) has a label showing the total weight of all Atoms beneath it.
    
</v-clicks>

<v-clicks>

1. **Generate a Random Target:** The worker picks a random number r between 0 and the **Total Weight** of the entire database (the root's weight).
2. **The Descent:**
    
</v-clicks>

<v-clicks>

- Starting at the root, the worker looks at the weights of the children nodes.
- It subtracts each child's weight from r one by one.
- When r becomes less than the weight of a specific child, the worker "descends" into that branch.
<br>

</v-clicks>
    
<v-clicks>
        
3. **The Leaf:** This process repeats until the worker hits a leaf (an Atom).
4. **Transformation:** The worker performs the task (like updating importance) on that specific Atom.


</v-clicks>

---

# The Atom - Leaf Problem

<v-clicks>

One problem with above approach is it assumes that the PathMap stores Atoms at leaves. but Atoms can be found at every stage of the PathMap which can be skipped by the algorithm

- The solution
	$$agg w(v)=w(v_{self})+\sum agg w(child)$$

Where $w(v_{self})$ is the weight of the atom itself. With this the random walk becomes

1. **Generate r** based on the aggregate weight of the current node.
2. **Check Self:** Is $r<w(vself)$?
    - **If Yes:** Stop here. You have selected the Atom at this internal node. Transform it and finish the walk.
    - **If No:** Subtract w(vself​) from r and proceed to check the children.
3. **Check Children:** Continue the subtraction logic with the branches $(r−w(child1), etc.)$ as described before.

</v-clicks>

---

# Chunked Path Queue

<v-clicks>

- **Trie Partitioning:** Slices the PathMap at a fixed depth (e.g., 4–6 bytes) into **Sub tree Chunks**.
- **Priority Queue:** Chunks are managed in a lock-free queue and sorted by a **Score Function $s(c)$**:
    - **Importance:** $s(c)=agg w(c)$ (Visit high-weight areas).
    - **Age:** $s(c)=t_{now} − t_{last}$ (Visit neglected areas).    
- **Worker Batches:** Threads "Pop" a chunk and process **256–2048 Atoms** in a single pass.
- **Performance Gains:**  
    - **Cache Locality:** Drastically reduces memory latency by keeping data in L1/L2 cache.
    - **Near-Linear Scaling:** Minimizes queue churn and allows multiple cores to work without locking.

</v-clicks>

---

# Transformation Operations

<v-clicks>

- **Decoupled Logic:** The traversal engine only handles _sampling_ (selection); the **Transform** is the actual work performed on each Atom.
- **Common Background Operations:**
    - **Importance Decay:** Reducing "Short-Term Importance" (STI) values over time to model forgetting.
    - **Truth Value Updates:** Propagating evidence or refining confidence scores across the Atomspace.
    - **Cache Management:** Identifying and "evicting" stale data to free up memory.
- **MeTTa Integration:** Transforms are defined in high-level languages (MeTTa/Python) for flexibility, while the core execution remains in Rust for speed.
- **State Updates:**
    1. Worker applies logic to a single Atom.
    2. If the Atom's weight changes, the **Δ (delta)** is calculated.
    3. The delta is propagated back up the tree to update parent aggregate weights.

</v-clicks>
---
# Implementation Overview

Using PathMap as a Sampling Tree for MORK Atomspace

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

---
layout: default
---

# Architecture Overview

<div class="grid grid-cols-2 gap-4">

<div>

## Core Components

<v-clicks>

- **WeightedAtomSweep** - Main orchestrator
- **TransversalEngine** - Path discovery
- **Operation** - Atom transforms
- **WeightedMap** - PathMap wrapper

</v-clicks>

</div>

<div>

```mermaid
graph TB
    WAS[WeightedAtomSweep]
    TE[TransversalEngine]
    OP[Operations]
    WM[WeightedMap]

    WAS --> TE
    WAS --> OP
    WAS --> WM

    %% WAS: Blue (White text)
    style WAS fill:#4a73a0,stroke:#345171,stroke-width:2px,color:#fff
    
    %% TE: Green (White text)
    style TE fill:#6d8c56,stroke:#4e643d,stroke-width:2px,color:#fff
    
    %% OP: Orange (Black text for high contrast)
    style OP fill:#c0853d,stroke:#8e622d,stroke-width:2px,color:#000
    
    %% WM: Purple (White text)
    style WM fill:#8e6a9e,stroke:#664c71,stroke-width:2px,color:#fff
```

</div>

</div>

---
layout: two-cols
---

# Weighted Atom Sweeps (WAS) Core Type

Generic over three parameters

```rust
pub struct WeightedAtomSweep<T, O, H>
where
    T: SweepTransversalEngine<H>,
    O: KernelOperation<H>,
    H: AtomHeader,
{
    pub traversal: Arc<T>,
    pub operations: Vec<O>,
    pub settings: WeightedAtomSweepSettings,
    pub map: WeightedMap<H>,
}
```

<v-clicks>

- `T`: Traversal strategy (pluggable)
- `O`: Operation type (composable)
- `H`: Atom header metadata

</v-clicks>

::right::

Current implementation of PathMap in MORK
```rust
pub struct ServerSpace {
    /// The global symbol table used by the primary map
    global_symbol_table: bucket_map::SharedMappingHandle,
    /// ZipperHead for accessing the primary map
    primary_map: ZipperHeadOwned<()>,
    /// ZipperHead for accessing status and permissions associated with paths
    pub(crate) status_map: StatusMap,
    /// Guard to ensure high-level operations can be atomic
    permission_guard: Mutex<()>,
}
```

---
layout: center
class: text-center
---

# Traversal Implementation
## How atoms are discovered

---
layout: default
---

# Traversal Engine Trait

<div class="grid grid-cols-2 gap-4">

<div>

## Core Interface

```rust {all|2|3|all}
pub trait TransversalEngine<H: AtomHeader> {
    fn next_atom(
        &self,
        zipper: ReadZipperTracked<H>
    ) -> Result<AtomPosition, impl Error>;
}
```

<v-clicks>

- Takes **ReadZipper** for tree navigation
- Returns **AtomPosition** (path as `Vec<u8>`)
- Result-based error handling

</v-clicks>

</div>

<div>

## Thread-Safe Supertrait

```rust {all}
pub trait SweepTransversalEngine<H>:
    for<'a> TransversalEngine<H>
    + Send
    + Sync
    + Clone
    + Debug
    + 'static
{ }
```

<v-clicks>

- `Send + Sync` for thread safety
- `Clone` for multi-thread sharing
- `'static` lifetime requirement

</v-clicks>

</div>

</div>

---
layout: default
---

# Traversal Strategies (Paper)

From the paper - pluggable strategies

<v-clicks>

## 1. Weighted Random Walk

```
1. Start at root with r ~ U(0, agg_w(root))
2. Scan children, subtract agg_w until r < agg_w(child)
3. Descend to selected child
4. Repeat until leaf → apply transform
```

**Probability:** `P(atom_a) = w(a) / Σ w(b)`

## 2. Chunked Path Queue

```
1. Partition trie at depth d into chunks
2. Maintain priority queue with score s(c)
3. Pop highest-score chunk
4. Process N atoms, update metadata
5. Push chunk back to queue
```

**Score functions:** `agg_w(c)`, `atoms_left(c)`, `t_now - t_last`

</v-clicks>

---
layout: center
class: text-center
---

# Operation System
## How transforms are applied

---
layout: default
---

# Operation Trait

<div class="grid grid-cols-2 gap-4">

<div>

## Basic Operation

```rust {all|2|3|all}
pub trait Operation<H: AtomHeader> {
    fn name(&self) -> &str;

    fn transform(
        &self,
        zipper: Arc<AtomPosition>
    ) -> ();
}
```

<v-clicks>

- **Stateless** transformations
- Operate on `Arc<AtomPosition>`
- Named for debugging/logging

</v-clicks>

</div>

<div>

## Kernel Operation

```rust {all}
pub trait KernelOperation<H>:
    Operation<H>
    + Send
    + Sync
    + Clone
    + Debug
    + PartialEq
    + 'static
{ }
```

<v-clicks>

- Thread-safe operations
- Comparable for deduplication
- Clonable for distribution

</v-clicks>

</div>

</div>

---
layout: default
---

# Observer Pattern

Dynamic operation subscription

```rust {all|6|7|all}
pub trait OperationObserver<H, O>
where
    H: AtomHeader,
    O: Operation<H>,
{
    fn subscribe(&mut self, observer: O);
    fn unsubscribe(&mut self, observer: O);
}
```

<v-clicks>

## Implementation in WAS

```rust
impl<T, O, H> OperationObserver<H, O> for WeightedAtomSweep<T, O, H> {
    fn subscribe(&mut self, operation: O) {
        self.operations.push(operation);
    }

    fn unsubscribe(&mut self, operation: O) {
        self.operations.retain(|op| op != &operation);
    }
}
```

</v-clicks>

---
layout: default
---

# Operation Execution

Sequential application to each atom

```rust {all|4-6|all}
let operations = self.operations.clone();
let atom = Arc::new(atom_receiver.recv().unwrap());

for op in operations {
    op.transform(atom.clone().into());
}
```

<v-clicks>

- Operations cloned for thread execution
- Applied **sequentially** in order
- All share same `Arc<AtomPosition>`
- **Future:** Parallel operation execution

</v-clicks>

---
layout: center
class: text-center
---

# Concurrency Model
## Two-stage pipeline with message passing

---
layout: default
---

# Current Concurrency Design

Two-thread pipeline

```mermaid
graph LR
    T1[Thread 1:<br/>Traversal] -->|mpsc::channel| T2[Thread 2:<br/>Operations]
    T2 --> M[WeightedMap]

    style T1 fill:#7ed321
    style T2 fill:#f5a623
    style M fill:#bd10e0
```

<v-clicks>

## Thread Responsibilities

**Thread 1 - Traversal:**
- Navigates PathMap using `ReadZipper`
- Calls `engine.next_atom()` to discover paths
- Sends `AtomPosition` via channel

**Thread 2 - Operations:**
- Receives `AtomPosition` from channel
- Wraps in `Arc` for shared access
- Applies all operations sequentially

</v-clicks>

---
layout: default
---

# Concurrency Implementation

```rust {all|2|5-10|13-19|all}
pub fn spawn(self) -> Arc<ZipperHeadOwned<H>> {
    let (atom_sender, atom_receiver) = mpsc::channel::<AtomPosition>();

    // Thread 1: Traversal
    std::thread::spawn(move || {
        let engine = self.traversal.clone();
        let traverse_zp = self.map.read_zipper_at_borrowed_path(&[]).unwrap();
        let atom_path = engine.next_atom(traverse_zp).unwrap();
        atom_sender.send(atom_path).unwrap();
    });

    // Thread 2: Operations
    std::thread::spawn(move || {
        let operations = self.operations.clone();
        let atom = Arc::new(atom_receiver.recv().unwrap());
        for op in operations {
            op.transform(atom.clone().into());
        }
    });

    self.map.into_inner()
}
```

---
layout: default
---

# Concurrency Primitives

<v-clicks>

## Message Passing
- `mpsc::channel<AtomPosition>` - Multi-producer, single-consumer
- Sends atom paths from traversal to operations
- Unbounded channel (for now)

## Atomic Reference Counting
- `Arc<T>` - Thread-safe reference counting
- `Arc<TransversalEngine>` - Shared traversal strategy
- `Arc<AtomPosition>` - Shared atom path across operations

## Thread Safety
- All components are `Send + Sync`
- No shared mutable state (functional zipper model)
- Lock-free PathMap access via zippers

</v-clicks>

---
layout: default
---

# Zipper Semantics

Lock-free concurrent access from paper

<v-clicks>

```
1. Worker clones current root pointer (Arc clone, no copy)
2. Transform mutates atom in local zipper → delta tree
3. Worker merges delta atomically via CAS
4. On CAS failure: retry with new root
```

## Benefits

- **No locks** - Each reader gets consistent view
- **Isolated mutations** - Changes in local zipper
- **Atomic publication** - Single CAS operation
- **Retry logic** - Automatic conflict resolution

## Current Implementation

- Uses `ReadZipperTracked<H>` for traversal
- Returns `Arc<ZipperHeadOwned<H>>` after spawn
- **TODO:** Implement write zipper and CAS merge

</v-clicks>

---
layout: center
class: text-center
---

# Using the Sweep
## Initialization and execution

---
layout: default
---

# Creating a Sweep

```rust {all|2-4|6-9|11-13|all}
// 1. Define your types
type MyHeader = ...;
type MyEngine = ...;
type MyOperation = ...;

// 2. Create the sweep
let sweep = WeightedAtomSweep::<MyEngine, MyOperation, MyHeader>::new(
    Arc::new(traversal_engine),
    vec![op1, op2, op3],
);

// 3. Launch concurrent execution
let map = sweep.spawn();
```

<v-clicks>

- Generic construction with concrete types
- Traversal engine wrapped in `Arc`
- Operations provided as vector
- `spawn()` returns map for access

</v-clicks>

---
layout: default
---

# Dynamic Operation Management

Using the observer pattern

```rust {all|2-4|6-8|all}
// Subscribe new operations
let mut sweep = WeightedAtomSweep::new(...);
sweep.subscribe(importance_decay_op);
sweep.subscribe(cache_eviction_op);

// Unsubscribe operations
sweep.unsubscribe(importance_decay_op);
// cache_eviction_op continues to run
```

<v-clicks>

- Add operations at runtime
- Remove operations without restart
- Order preserved in vector
- **Future:** Subscribe/unsubscribe during execution

</v-clicks>

---
layout: default
---

# Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant W as WeightedAtomSweep
    participant T as Traversal Thread
    participant O as Operations Thread
    participant M as WeightedMap

    U->>W: new(engine, ops)
    U->>W: spawn()
    W->>T: spawn thread
    W->>O: spawn thread
    W->>U: return Arc<Map>

    loop For each atom
        T->>T: next_atom()
        T->>O: send(AtomPosition)
        O->>O: for each operation
        O->>O: transform(atom)
    end
```

---
layout: center
class: text-center
---

# Future Updates
## Planned architectural improvements

---
layout: default
---

# Future: Multiple Traversal Engines

Each engine runs in its own thread

<v-clicks>

## Current vs Future

<div class="grid grid-cols-2 gap-4">

<div>

### Current (Single Engine)

```
Traversal Thread (1)
    ↓
Operations Thread (1)
```

One traversal strategy at a time

</div>

<div>

### Future (Multi-Engine)

```
Engine 1 Thread → Ops 1
Engine 2 Thread → Ops 2
Engine 3 Thread → Ops 3
```

Multiple strategies in parallel

</div>

</div>

</v-clicks>

---
layout: default
---

# Future Architecture

```mermaid
graph TB
    WAS[WeightedAtomSweep]

    subgraph "Traversal Engines"
        E1[Random Walk<br/>Thread 1]
        E2[Chunk Queue<br/>Thread 2]
        E3[Age-Based<br/>Thread 3]
    end

    subgraph "Operation Sets"
        O1[Ops Set 1]
        O2[Ops Set 2]
        O3[Ops Set 3]
    end

    WAS --> E1
    WAS --> E2
    WAS --> E3

    E1 -->|channel| O1
    E2 -->|channel| O2
    E3 -->|channel| O3

    style WAS fill:#4a90e2
    style E1 fill:#7ed321
    style E2 fill:#7ed321
    style E3 fill:#7ed321
```

---
layout: default
---

# Future: Observer Pattern in Engines

Engines emit events, operations observe

<v-clicks>

## Current Design

```rust
// WAS implements OperationObserver
sweep.subscribe(operation);  // Operations managed by WAS
```

Operations are **owned** by the sweep

## Future Design

```rust
// Each engine implements OperationObserver
engine1.subscribe(importance_op);
engine2.subscribe(cache_op);
engine3.subscribe(learning_op);
```

Operations **subscribe** to specific engines

</v-clicks>

---
layout: default
---

# Future: Engine Observer Trait

```rust {all|7-9|all}
pub trait TraversalEngineObserver<H, O>
where
    H: AtomHeader,
    O: Operation<H>,
{
    // Emit atom discovery event
    fn notify_observers(&self, atom: Arc<AtomPosition>);
    fn subscribe(&mut self, observer: O);
    fn unsubscribe(&mut self, observer: O);
}
```

<v-clicks>

## Benefits

- **Decoupling** - Engines don't know about WAS
- **Flexibility** - Different ops per engine
- **Parallelism** - Engines run independently
- **Composability** - Mix and match engines/ops

</v-clicks>

---
layout: default
---

# Future: Multi-Engine Configuration

```rust {all|2-11|13-15|all}
// Create multiple engines with their own operations
let importance_engine = WeightedRandomWalk::new()
    .subscribe(stim_decay_op)
    .subscribe(importance_spread_op);

let maintenance_engine = ChunkedPathQueue::new(chunk_size: 1024)
    .subscribe(cache_eviction_op)
    .subscribe(freshness_decay_op);

let learning_engine = AgeBasedTraversal::new()
    .subscribe(hebbian_update_op);

// WAS orchestrates all engines
let sweep = WeightedAtomSweep::new()
    .add_engine(importance_engine)
    .add_engine(maintenance_engine)
    .add_engine(learning_engine);

sweep.spawn();  // All engines run concurrently
```

---
layout: default
---

# Future: Execution Model

```mermaid
graph TB
    subgraph "Engine 1: Importance"
        E1[Weighted Random Walk]
        E1 --> O1A[STI Decay]
        E1 --> O1B[Importance Spread]
    end

    subgraph "Engine 2: Maintenance"
        E2[Chunked Queue]
        E2 --> O2A[Cache Eviction]
        E2 --> O2B[Freshness Decay]
    end

    subgraph "Engine 3: Learning"
        E3[Age-Based]
        E3 --> O3A[Hebbian Update]
    end

    M[WeightedMap]

    E1 -.-> M
    E2 -.-> M
    E3 -.-> M

    style E1 fill:#7ed321
    style E2 fill:#f5a623
    style E3 fill:#bd10e0
```

All engines read/write to shared map via zippers

---
layout: default
---

# Future: Settings Configuration

Enhanced settings for multi-engine

```rust {all|3-7|9-13|all}
pub struct WeightedAtomSweepSettings {
    // Global settings
    pub max_concurrent_engines: usize,
    pub channel_buffer_size: usize,
    pub enable_metrics: bool,
    pub zipper_merge_strategy: MergeStrategy,

    // Per-engine settings
    pub engine_configs: HashMap<String, EngineConfig>,
}

pub struct EngineConfig {
    pub frequency_hz: f64,           // How often to run
    pub batch_size: usize,            // Atoms per batch
    pub priority: u8,                 // Scheduling priority
    pub weight_refresh_interval: usize,
}
```

---
layout: default
---

# Implementation Roadmap

<v-clicks>

## Phase 1: Current (Implemented)
- ✅ Trait-based traversal engine
- ✅ Operation trait and observer pattern
- ✅ Basic two-thread concurrency
- ✅ Single traversal engine support

## Phase 2: Near-Term
- 🔲 Implement weighted random walk engine
- 🔲 Implement chunked path queue engine
- 🔲 Add write zipper and CAS merge
- 🔲 Process multiple atoms per spawn

## Phase 3: Multi-Engine
- 🔲 Move observer pattern to engines
- 🔲 Support multiple concurrent engines
- 🔲 Per-engine operation subscriptions
- 🔲 Engine scheduling and coordination

</v-clicks>

---
layout: default
---

# Key Design Principles

<v-clicks>

## 1. Trait-Based Polymorphism
Replace algorithms via traits, not code changes

## 2. Lock-Free Concurrency
Zipper semantics eliminate locks

## 3. Functional Data Structures
Immutable tries with delta merging

## 4. Observer Pattern
Dynamic operation composition

## 5. Pipeline Parallelism
Separation of traversal and transformation

</v-clicks>

---
layout: default
---

# Performance Considerations

From the paper

<v-clicks>

## Typical Parameters

| Parameter | Range | Effect |
|-----------|-------|--------|
| Chunk size | 256-2048 | Cache locality vs queue churn |
| Partition depth | 4-6 bytes | Number of chunks |
| Weight refresh | 8-32 updates | Amortize counter maintenance |
| Worker threads | #CPU cores | Near-linear speedup |

## Complexity

- **Weighted Random Walk**: O(trie depth) per atom
- **Weight Update**: O(trie depth) propagation via `fetch_add`
- **Chunk Queue**: O(log chunks) priority queue operations

</v-clicks>

---
layout: default
---

# Weight Aggregation (Paper)

<v-clicks>

Embedding weights in the trie

- Each node stores aggregate weight
$$agg_w(v) = Σ w(a) for a ∈ subtree(v)$$

- On weight update $Δ$:
1. Apply transform to atom
2. Propagate $Δ$ up to root
3. Use fetch_add on each ancestor $(O(trie depth))$

- Sampling:
1. Start with $r ~ U(0, agg_w(root))$
2. Scan children, subtract $agg_w$
3. When $r < agg_w(child) → descend$
4. Repeat until leaf

**Cost**: $O(trie depth)$ amortized per update

**TODO**: Implement in WeightedMap

</v-clicks>

---
layout: center
class: text-center
---

# Summary

---
layout: default
---

# Current State

<v-clicks>

## Implemented
- ✅ Trait-based architecture for extensibility
- ✅ Generic type system (Engine, Operation, Header)
- ✅ Observer pattern for operation management
- ✅ Two-thread concurrency pipeline
- ✅ Message passing via MPSC channels
- ✅ Arc-based shared atom access

## Limitations
- Single atom processing per spawn
- Single traversal engine at a time
- Operations owned by WAS, not engines
- Sequential operation execution
- No weight aggregation in map yet

</v-clicks>

---
layout: default
---

# Future Direction

<v-clicks>

## Planned Improvements

1. **Multiple Engines** - Each in own thread, own operations
2. **Engine Observers** - Engines emit events, ops subscribe
3. **Weight Aggregation** - Implement sampling tree in PathMap
4. **Continuous Processing** - Loop over atoms, not single-shot
5. **Engine Scheduling** - Coordinate multiple engines
6. **Settings System** - Per-engine configuration
7. **Metrics & Monitoring** - Performance tracking
8. **Write Zippers** - CAS-based conflict resolution

## Design Philosophy

**Extend the data structure, not the algorithm**
Keep per-atom logic in high-level language (MeTTa/PyMeTTa)

</v-clicks>

---
layout: center
class: text-center
---

# Thank You

## Questions?

<div class="pt-12 text-sm">

**Repository**: weighted-atom-sweep
<br>
**Paper**: "Using PathMap as a Sampling Tree for Weighted Atom Sweeps"
<br>
**Author**: Ben Goertzel (July 19, 2025)

</div>

---

## Our Questions!!!
<v-clicks>
- Should there be multiple traversals coupled with operations? 
- What/Where are these operations (maintenance kernels–importance updating, freshness de-
cay, cache eviction, etc.)?
- Is a single weight sufficient?
</v-clicks>

---
layout: end
---

# Additional Resources

<div class="grid grid-cols-2 gap-8">

<div>

<v-clicks>

## Key Files

- `src/sweep.rs` - Main orchestrator
- `src/traversal.rs` - Engine traits
- `src/operation.rs` - Operation system
- `src/map.rs` - Weighted PathMap

</v-clicks>

</div>

<div>

<v-clicks>

## Next Steps

1. Implement traversal engines
2. Add weight aggregation
3. Multi-atom processing
4. Move to multi-engine model

</v-clicks>

</div>

</div>
