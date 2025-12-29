## Summary

This week focused on eliminating heap allocations from the main update loop and establishing a clear, allocator-driven memory strategy for the particle system. A custom pool allocator was implemented for particle lifetime management, and multiple container layouts (AoS, SoA, allocated) were benchmarked to evaluate cache and branch behavior. A frame-based monotonic allocator was explored for temporary memory; after in-depth investigation, its usage was intentionally constrained due to data-dependent allocation patterns in spatial queries. The resulting system provides deterministic particle memory reuse, measurable performance improvements, and a solid foundation for multithreading and profiling in Week 4.

## Daily Progress Overview

**Day 1** Profiled allocation hotspots in particle spawn/despawn, spatial partitioning, and temporary buffers; defined allocator ownership rules and documented a clear allocation strategy.

**Day 2** Implemented a fixed-capacity, free-list-based particle pool allocator with debug checks and unit tests validating deterministic reuse and zero heap allocations during spawn/despawn.

**Day 3** Refactored particle storage to use index-based access backed by the pool allocator, maintaining stable IDs and validating correctness under stress tests.

**Day 4** Implemented a monotonic FrameArena and evaluated its use for UniformGrid rebuilds and neighbor queries; 
* This investigation took **three additional days** due to allocator-design edge cases.

**Day 8** Benchmarked AoS, SoA, and allocated layouts, improving cache locality and reducing branch overhead in the update loop.

**Day 9** Ran comparative benchmarks across layouts and allocators, captured performance deltas, and documented design decisions and trade-offs.

## Benchmarks and Results

`'Benchmark Time CPU Iterations'`

`'BM_Update_AoS/1000 385 ns 377 ns 1866667'`

`'BM_Update_AoS/10000 400 ns 392 ns 1672533'`

`'BM_Update_AoS/50000 514 ns 499 ns 1189762'`

`'BM_Update_SoA/1000 43.6 ns 43.0 ns 16000000'`

`'BM_Update_SoA/10000 45.4 ns 46.0 ns 11200000'`

`'BM_Update_SoA/50000 56.7 ns 57.0 ns 9869117' `

`'BM_Update_Allocated/1000 9.26 ns 9.21 ns 74666667'`

`'BM_Update_Allocated/10000 9.76 ns 9.77 ns 71936918'`

`'BM_Update_Allocated/50000 14.3 ns 13.9 ns 41578176'`

Benchmarks clearly demonstrate the impact of memory layout and allocator strategy:

* **SoA layout** significantly outperforms AoS due to improved cache locality.
* **Pool-allocated particle storage** provides the best update performance by eliminating pointer chasing and heap traffic.
* **Heap allocations in hot paths** were successfully eliminated for particle lifetime management.
* Allocator-backed layouts consistently outperform `std::vector`-based approaches under high particle counts.

<img width="571" height="459" alt="image" src="https://github.com/user-attachments/assets/86b7a129-b588-4eb6-a263-8ae4cb325602" />

These results validate the allocator and data-oriented design decisions made during the week.

## Challenges and Resolutions

### Frame Arena and Spatial Partitioning

The primary challenge was integrating a monotonic frame allocator into UniformGrid rebuilds and neighborhood queries. These operations exhibit:

* Data-dependent allocation sizes
* Variable iteration counts
* Potential worst-case memory spikes in dense particle distributions

This makes them a poor fit for monotonic allocators, which require predictable allocation patterns.

**Resolution:**
FrameArena support remains implemented but **intentionally unwired** from UniformGrid topology and neighbor queries. It is reserved for deterministic scratch use cases where allocation bounds are known. This decision avoids over-provisioning, allocator exhaustion, and unstable behavior in dense scenarios.

### Allocation Safety vs Performance

Several allocator refactors revealed correctness risks (double frees, invalid pointer reuse, capacity overflows), leading to additional debug checks, unit tests, and simplifications.

**Resolution:**
Allocator usage was restricted to cases where correctness and lifetime semantics are explicit and enforceable.

## Conclusions and Insights

* Custom allocators are correctness tools, not blanket performance optimizations.
* Monotonic allocators require bounded and predictable allocation patterns; forcing them into data-dependent loops introduces instability.
* Pool allocators are ideal for particle lifetime management due to fixed capacity and reuse semantics.
* Data layout (AoS vs SoA) has a larger performance impact than allocator choice once heap traffic is removed.
* Explicitly deciding *where not to use* a custom allocator is a senior-level design outcome, not a failure.

## Outcome

Week 3 goals were achieved with measurable improvements:

* Zero heap allocations in the main particle update loop.
* Deterministic, allocator-backed particle storage.
* Clear performance gains from data-oriented layouts.
* A robust memory model ready for multithreading, job systems, and profiling in Week 4.

FrameArena remains available for future tasks where its usage model is appropriate, particularly in multithreaded or job-based execution contexts.
