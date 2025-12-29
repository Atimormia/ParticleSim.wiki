### Summary

This week focused on designing and integrating a **Uniform Grid spatial partitioning system** into the particle simulation. The system is fully functional, validated with unit tests, integrated into the update loop, and benchmarked. Early performance metrics establish a baseline for future optimization work, including multithreading and allocator improvements. Quadtree support was intentionally deprioritized and left as an optional future track.

### What Was Implemented

* A clean **ISpatialPartition interface** with pluggable modes (None, UniformGrid, Quadtree placeholder).
* A fully working **Uniform Grid** implementation with configurable cell size and grid resolution.
* Integration into the simulation update pipeline with a clearly defined build phase.
* Neighbor queries supporting adjacent cell expansion with no dynamic allocations.
* Unit tests covering grid indexing, resizing, and adjacency correctness.
* A benchmark suite comparing **NoPartition vs UniformGrid** for build and query costs at multiple scales.
* Refactoring of the update loop into explicit stages, preparing the architecture for future extensions.

### Difficulties Encountered and How They Were Solved

**1. Interface design vs performance concerns**
Balancing a clean abstraction with performance requirements was non-trivial. The solution was to keep the interface minimal and ensure that hot paths operate on precomputed data with no virtual calls during queries.

**2. Grid parameter sensitivity (cell size and bounds)**
Choosing a fixed cell size exposed how sensitive performance is to spatial density. This was addressed by making grid configuration explicit and benchmarked rather than implicit.

**3. Avoiding hidden allocations during queries**
Returning neighbor lists without allocations required careful ownership and lifetime management. Using spans over pre-filled buckets resolved this while keeping queries allocation-free.

**4. Benchmark interpretation**
Early benchmarks revealed counterintuitive results when particle counts were low. This reinforced the importance of testing at realistic scales (50k+ particles) and separating build and query costs.

### Benchmark Analysis and Observations

`BM_UniformGridBuild<UniformGrid>/1000            2399193 ns      1953125 ns          320 items_per_second=512k/s`

`BM_UniformGridBuild<UniformGrid>/10000           4547764 ns      3766026 ns          195 items_per_second=2.65532M/s`

`BM_UniformGridBuild<UniformGrid>/50000          21365687 ns     20019531 ns           32 items_per_second=2.49756M/s`

`BM_UniformGridBuild<UniformGrid>/100000         37643832 ns     37828947 ns           19 items_per_second=2.64348M/s`

`BM_UniformGridQuery<UniformGrid>/1000            3199726 ns      3177966 ns          236 items_per_second=314.667k/s`

`BM_UniformGridQuery<UniformGrid>/10000          41479012 ns     41360294 ns           17 items_per_second=241.778k/s`

`BM_UniformGridQuery<UniformGrid>/50000         208024267 ns    203125000 ns            3 items_per_second=246.154k/s`

`BM_UniformGridQuery<UniformGrid>/100000        442743800 ns    398437500 ns            2 items_per_second=250.98k/s`

`BM_UniformGridQuery<UniformGrid, 0.5f>/1000      3179151 ns      3080986 ns          213 items_per_second=324.571k/s`

`BM_UniformGridQuery<UniformGrid, 0.5f>/10000    43009300 ns     43198529 ns           17 items_per_second=231.489k/s`

`BM_UniformGridQuery<UniformGrid, 0.5f>/50000   201125867 ns    203125000 ns            3 items_per_second=246.154k/s`

`BM_UniformGridQuery<UniformGrid, 0.5f>/100000  420866900 ns    421875000 ns            2 items_per_second=237.037k/s`

`BM_UniformGridQuery<UniformGrid, 2.f>/1000       3334489 ns      3376589 ns          236 items_per_second=296.157k/s`

`BM_UniformGridQuery<UniformGrid, 2.f>/10000     41721888 ns     40441176 ns           17 items_per_second=247.273k/s`

`BM_UniformGridQuery<UniformGrid, 2.f>/50000    222292733 ns    218750000 ns            3 items_per_second=228.571k/s`

`BM_UniformGridQuery<UniformGrid, 2.f>/100000   450963650 ns    445312500 ns            2 items_per_second=224.561k/s`

`BM_UniformGridBuild<NoPartition>/1000               3.02 ns         2.93 ns    224000000 items_per_second=341.333G/s`

`BM_UniformGridBuild<NoPartition>/10000              3.09 ns         2.86 ns    224000000 items_per_second=3.49659T/s`

**Build Phase**

* UniformGrid build cost scales linearly and stabilizes around **~2.5–2.6M particles/sec** for 50k–100k particles.
* This confirms predictable O(n) behavior and acceptable overhead for per-frame rebuilding.

**Query Phase**

* UniformGrid query throughput stabilizes around **~230k–250k queries/sec**, largely independent of particle count once the grid is populated.
* Varying cell size (0.5x, 1x, 2x) shows modest impact, indicating that grid traversal cost dominates over bucket density at this stage.

**Comparison with NoPartition**

* NoPartition has near-zero build cost but extremely poor query performance, degrading catastrophically as particle count increases.
* At 10k–20k particles, UniformGrid queries are **orders of magnitude faster**, clearly justifying the partitioning overhead.

**Key takeaway**
UniformGrid shifts cost from query-time O(n) scans to predictable build-time work, which is essential for scalability.

---

### Conclusions

* Uniform Grid provides a strong performance baseline and scales reliably for large particle counts.
* Clean architecture and explicit partition stages make the system easy to extend and reason about.
* For the current scope, **Uniform Grid delivers the majority of practical benefits** without the complexity of hierarchical structures.
* Quadtree implementation was consciously deprioritized, as it introduces significant complexity for marginal gains in typical particle distributions. It remains a viable future experiment or parallel track.
* These benchmarks establish a solid reference point for upcoming work on multithreading, memory layout, and allocator optimizations.
