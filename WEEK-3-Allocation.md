# **WEEK 3 GOAL RESULT**

* Zero heap allocations in the main update loop.
* Custom pool allocator for particles.
* Frame arena for temporary memory.
* Improved cache locality and branch behavior.
* Benchmarks clearly showing allocator and layout impact.
* A solid base for multithreading and profiling in Week 4.

---

# **DAY 1 - Allocation Hotspot Analysis + Allocator Strategy Design**

### **Technical Tasks**

* Identify allocation hotspots:

  * Particle spawn/despawn.
  * UniformGrid bucket growth.
  * Temporary vectors in update loops.

* Document allocator strategy:

  * Particle storage: pool allocator.
  * Temporary frame data: monotonic arena.
  * Long-lived engine objects: std::allocator.

* Define allocator interfaces:

  * `IParticleAllocator`
  * `FrameArena`

* Decide ownership model:

  * Particle IDs are stable.
  * Memory reuse is mandatory.

### **Definition of Done**

* Allocation map documented in README or design doc.
* Clear decision on which allocator is used where.
* No code changes yet, only design and profiling.

---

# **DAY 2 - Particle Pool Allocator Implementation**

### **Technical Tasks**

* Implement `ParticlePoolAllocator`:

  * Fixed-size blocks.
  * Free-list based reuse.
  * Configurable max particle count.

* API:

  * `Particle* allocate()`
  * `void deallocate(Particle*)`
  * `size_t capacity() const`

* Add debug checks:

  * Double free detection in debug builds.
  * Bounds checking.

* Unit tests:

  * Allocate all particles.
  * Free half, reallocate.
  * Ensure pointer reuse.

### **Definition of Done**

* Pool allocator passes all unit tests.
* No heap allocations during particle spawn/despawn.
* Deterministic reuse behavior confirmed.

---

# **DAY 3 - Allocator-Aware ParticleContainer Refactor**

### **Technical Tasks**

* Refactor `ParticleContainer`:

  * Replace `std::vector<Particle>` with:

    * index-based storage backed by pool allocator.
  * Maintain SoA-friendly layout if already started.

* Introduce:

  * `std::vector<uint32_t> activeParticleIDs`
  * Optional generation counter for safety.

* Update removal logic:

  * `removeDeadParticles()` returns IDs to pool.

* Add stress tests:

  * Spawn and destroy particles in tight loops.

### **Definition of Done**

* ParticleContainer uses custom allocator transparently.
* No memory leaks.
* Behavior unchanged from external API perspective.

---

# **DAY 4 - Frame Arena Allocator + Temporary Data Optimization**

### **Technical Tasks**

* Implement `FrameArena` (monotonic allocator):

  * Linear allocation.
  * Reset once per frame.

* Use arena for:

  * UniformGrid bucket rebuild temporary storage.
  * Neighbor query result buffers (if any).
  * Benchmark scratch memory.

* Add debug guard:

  * Assert arena reset per frame.

### **Definition of Done**

* No per-frame heap allocations in hot paths.
* Arena memory reused frame-to-frame.
* Verified via allocator instrumentation.

---

# **DAY 5 - Data-Oriented Optimizations (SoA, Cache, Branch Reduction)**

### **Technical Tasks**

* Review particle memory layout:

  * Convert frequently accessed data to SoA:

    * positions
    * velocities
    * lifetimes

* Align memory:

  * 16 or 32 byte alignment for float arrays.

* Optimize update loops:

  * Reduce pointer chasing.
  * Minimize branches inside loops.
  * Pre-calculate loop invariants.

* Optional:

  * Prepare SIMD-friendly loops without intrinsics.

### **Definition of Done**

* Update loop measurably faster.
* Cache miss reduction visible in profiler.
* Code remains readable and testable.

---

# **DAY 6 - Benchmarking, Comparison, and Documentation**

### **Technical Tasks**

* Benchmark comparisons:

  * std::allocator vs pool allocator.
  * heap per frame vs arena.
  * AoS vs partial SoA layout.

* Capture metrics:

  * Frame time.
  * Allocation count.
  * Memory usage.

* Update README:

  * Allocator diagrams.
  * Before/after graphs.
  * Design rationale.

### **Definition of Done**

* Clear benchmark evidence of improvements.
* Clean narrative for interview discussion.
* Week 3 improvements isolated and measurable.
