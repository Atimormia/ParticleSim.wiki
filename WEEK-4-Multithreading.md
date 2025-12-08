# **WEEK 4 – Final Result**

* Custom particle engine scaling to 1M particles.
* Two spatial partitioning algorithms.
* Custom memory allocator.
* Parallel update loop.
* Profiler with scoped timing.
* LTO + PGO optimization workflow.
* Comprehensive documentation and benchmarks.

---

# **DAY 1 – Thread Pool Scheduler (Core Parallel Infrastructure)**

### **Technical Tasks**

* Create `IScheduler` interface:

  * `parallelFor(begin, end, chunkSize, lambda)`
  * `submit(task)`
  * `wait()`

* Implement `ThreadPoolScheduler`:

  * Fixed number of worker threads (hardware_concurrency or config)
  * Work-stealing or simple shared queue
  * Use mutex + condition variable or spin queue

* Add unit tests:

  * Parallel sum of array
  * Task ordering tests
  * Stress test with 10k small tasks

### **Definition of Done**

* Stable thread pool capable of running parallel loops.
* All worker threads exit cleanly.
* No deadlocks under repeated submit/wait cycles.
* TSAN clean.

---

# **DAY 2 – Parallel Particle Update Loop**

### **Technical Tasks**

* Use `parallelFor` to split update step:

  * Particle position updates
  * Velocity integration
  * Lifetime reduction

* Ensure no shared writes:

  * Each particle updated independently
  * Behavior plugins must not write shared state without synchronization

* Add optional parallel behaviors:

  * gravity
  * attraction
  * constant acceleration field

* Benchmark:

  * Compare single-threaded and multi-threaded update
  * Validate scaling for 2, 4, and 8 threads

### **Definition of Done**

* Update loop 1.5x faster on 4 threads.
* Behavior plugin pipeline thread safe.
* No data races under TSAN.

---

# **DAY 3 – Threaded Spatial Partitioning (Grid + Quadtree)**

### **Technical Tasks**

* Implement parallel build for Uniform Grid:

  * Split particle index ranges across threads
  * Use per-thread local buckets then merge

* Implement parallel Quadtree build:

  * Optional (if too complex, skip full parallel tree construction)
  * Parallelize top-level quadrants:

    * Each thread builds a subtree

* Threaded neighbor queries:

  * Partition space by grid cells or quadtree leaf nodes
  * Query in parallel with no shared writes

* Add benchmarks comparing sequential vs parallel partitioning.

### **Definition of Done**

* Grid build fully parallel.
* Quadtree build top-level parallel (or optional fallback).
* No race conditions.
* At least 20 percent speedup for partitioning steps at 100k+ particles.

---

# **DAY 4 – RAII Profiling System (Scopes, Tree Output, CSV Export)**

### **Technical Tasks**

* Implement `ProfilerScope`:

  ```cpp
  class ProfilerScope {
     ProfilerScope(const char* name);
     ~ProfilerScope();
  };
  ```

* Use high-resolution clock and thread-local stacks to build a scope hierarchy.

* Output formats:

  * Human-readable nested tree (stdout)
  * CSV dump per-frame

* Instrument all critical sections:

  * update loop
  * spatial partitioning
  * allocator operations
  * behavior plugins
  * rendering step (if present)
  * scheduler task execution

* Add regression test:

  * Two consecutive runs produce ~similar profiles.

### **Definition of Done**

* Clear profiling report produced each frame or on shutdown.
* At least 10 distinct profiling scopes visible.
* CSV output readable by Excel/Sheets.

---

# **DAY 5 – CMake Optimization Presets and PGO Workflow**

### **Technical Tasks**

* Add CMake presets:

  * `debug`
  * `release`
  * `release-lto`
  * `release-lto-pgo-generate`
  * `release-lto-pgo-use`

* Implement PGO workflow:

  1. Build instrumented version.
  2. Run training simulation (e.g., 500 frames with 200k particles).
  3. Build optimized version using profile data.

* Compare performance:

  * release vs release-lto vs release-lto-pgo

* Collect:

  * binary size
  * update FPS
  * build time differences

### **Definition of Done**

* PGO build compiles and runs.
* LTO + PGO build is at least 5 to 10 percent faster.
* CMake presets documented.

---

# **DAY 6 – Final Integration, Benchmarks, and Project Polish**

### **Technical Tasks**

* Combine everything into final engine:

  * Threaded update loop
  * Threaded partitioning
  * Custom allocators
  * SoA layout if selected
  * Partitioning mode switch (grid, quadtree)
  * Build mode switch (debug, release, pgo)

* Run final benchmark suite:

  * 100k
  * 250k
  * 500k
  * 1M particles

* Create a final **performance report**:

  * charts of partitioning strategies
  * allocator benchmarks
  * scaling curves
  * effect of threading
  * effect of PGO

* Update README:

  * architecture overview
  * how to build
  * how to run
  * profiler usage
  * benchmarks

* Tag v1.0 release.

### **Definition of Done**

* Final engine compiles in all modes.
* All features documented.
* All benchmarks reproducible.
* No known correctness bugs.
* Ready for portfolio + interview discussion.
