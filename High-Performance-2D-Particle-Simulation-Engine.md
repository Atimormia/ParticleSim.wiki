# 1. Project Summary

Build a modular C++ engine capable of simulating tens of thousands to millions of particles in 2D with high performance. The engine must support different physical behaviors, spatial partitioning, parallel updates, profiling instrumentation, and configurable build-time optimizations.

The system must be written in modern C++ (C++20 or C++23), compiled with Clang or GCC.

---

# 2. Goals

1. Demonstrate mastery of **memory layout**, **custom allocation**, **cache efficiency**, and **parallelization**.
2. Produce a project suitable for **interview discussion**, **portfolio**, and **deep technical mastery**.
3. Provide a foundation for future extension during your second learning phase.

---

# 3. User Stories

### 3.1. As a *developer using the engine*, I want:

1. **To spawn particles** with defined properties (position, velocity, lifetime, type).
2. **To run the simulation** at a fixed timestep or real-time step.
3. **To query the engine** for particle count, updates per second, memory usage, and profiling data.
4. **To apply custom behaviors** (e.g., gravity, repulsion, attraction).
5. **To handle millions of particles** without the system freezing or stuttering.
6. **To switch between different spatial partitioning strategies** (none, uniform grid, quadtree).
7. **To run the engine in multithreaded mode** using a selectable scheduler.
8. **To build the engine** in different compilation modes:

   * Debug
   * Release
   * Release-LTO
   * Release-LTO with profiling (pgo)
9. **To instrument the code** so I can see where CPU time is going.

---

# 4. System Architecture Requirements

### 4.1. Core Components

* **Particle struct**

  * position (float x, y)
  * velocity (float x, y)
  * lifetime (float)
  * type (int or enum)
  * optional: mass, color, force accumulation

* **ParticleContainer**

  * vector-like container
  * API:

    * addParticle(particle)
    * removeDeadParticles()
    * getParticles()

* **UpdateSystem**

  * update positions
  * apply forces via behavior plugins
  * remove dead particles
  * optional: SIMD optimization stage

* **SpatialPartitioning**

  * interface: build(), queryNeighborhood(particleID)
  * implementations:

    * NoPartition
    * UniformGrid
    * Quadtree (Algo Track)

* **Allocator System**

  * Custom allocator for particle storage
  * Arena or pool-style allocator
  * Benchmark comparison against std::allocator

* **ParallelScheduler**

  * interface for running tasks in parallel
  * implementations:

    * SingleThreadScheduler
    * ThreadPoolScheduler (std::jthread or simple thread pool)

* **Profiler**

  * RAII-style scoped timers
  * dumps profiling info to stdout or CSV

---

# 5. Detailed Technical Requirements

## 5.1. Particle System

**Requirements:**

* Must support at least 1 million particles on a typical modern laptop.
* Update tick must not exceed:

  * **< 16 ms for 200k particles** on quad-core CPU
* Memory model must aim for SoA (structure of arrays) or hybrid AoS + SoA.

**Definition of Done:**

* Engine can spawn particles and update them in real-time.
* Engine runs a benchmark where it simulates at least 200k particles at >60 FPS.

**Acceptance Tests:**

* Stress test: spawn 1M particles, run 300 frames.
* Verify correct position updates after 100 frames (unit tests).

---

## 5.2. Spatial Partitioning

**Requirements:**

* Uniform grid implementation (fixed cell size, array of buckets).
* Algo Track:
** Quadtree implementation (dynamic tree, depth limit).
** Query function returns nearby particle indices efficiently.
** Must reduce neighbor query time at least **2x** at 100k+ particles.

**Definition of Done:**

* Switching partitioning strategy is possible at runtime or compile time.
* Benchmarks compare performance with and without partitioning.

**Acceptance Tests:**

* For known particle positions, neighbor queries return correct results.
* Benchmark shows measurable improvement vs no partitioning.

## 5.3 Visualization + Strategic Instrumentation (Strat Track)

* Integrate SDL2 / SFML / ImGui for lightweight rendering.
* Add overlays for:
** Grid partitions
** Thread pool usage
** Allocator stats
** Frame times and FPS
* Add toggleable modes to show different metrics.
** Benchmark + capture visual differences:
** Allocator impact
** Partitioning impact
** Layout (AoS vs SoA) impact
* Document observations in README for interview storytelling.

---

## 5.3. Custom Allocators

**Requirements:**

* Implement a **pool allocator** or **monotonic arena allocator** for particles.
* Must reduce allocation overhead for particle spawn and destruction.
* Provide benchmark comparing:

  * new/delete
  * std::pmr
  * custom allocator

**Definition of Done:**

* Allocator is used transparently by `ParticleContainer`.
* No memory leaks under Valgrind-like tooling.

**Acceptance Tests:**

* Massive spawn/despawn loop of 100k particles shows <20 percent allocation overhead compared to std.
* Unit test verifying allocator reuses blocks instead of hitting system malloc.

---

## 5.4. Parallel Update Loops

**Requirements:**

* Use a thread pool or std::execution parallel policies.
* Partition work by particle index range or by spatial grid cells.
* Must achieve at least **1.5x speedup on 4 threads** for heavy update loops.

**Definition of Done:**

* Engine runs in single-threaded and multi-threaded mode.
* No data races or undefined behavior.

**Acceptance Tests:**

* TSAN clean.
* Benchmark: 200k particles update at least 1.5x faster on four threads.

---

## 5.5. Profiling Tools

**Requirements:**

* RAII-profiler with:

  * scope name
  * start and end timestamp
  * tree-based output
* Output formats:

  * human-readable log
  * CSV for external graphing

**Definition of Done:**

* Every major stage is instrumented (update, partitioning, allocator).
* Profiling report shows per-frame timing breakdown.

**Acceptance Tests:**

* Two consecutive runs produce similar timing profiles (±10 percent).
* At least 8 profiling scopes visible in output.

---

## 5.6. Build Optimization Variants

**Requirements:**

* Debug build with full symbols.
* Release with high optimization (O3).
* Release with LTO.
* PGO workflow:

  * instrumented build -> training run -> optimized build.

**Definition of Done:**

* CMake presets allow switching variants with one command.

**Acceptance Tests:**

* PGO version performs at least 5 to 10 percent better than default release.
* LTO build reduces binary size.

---

# 6. Project Deliverables

1. Full C++ source code.
2. Benchmark suite.
3. README with:

   * architecture overview
   * instructions for running tests, benchmarks, and profiler
   * build instructions (CMake presets)
4. Performance report with graphs comparing:

   * partitioning strategies
   * allocator types
   * threaded vs non-threaded mode
   * build variants

---

# 7. Non-functional Requirements

* Code must follow modern C++ safety and readability standards.
* No UB in update loops or allocator logic.
* Avoid unnecessary heap allocations.
* Use static analysis (clang-tidy) to ensure quality.
