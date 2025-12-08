# **WEEK 3 GOAL RESULT**

* Complete spatial partitioning system (Grid + Quadtree).
* Fully functional custom allocator powering particle storage.
* Ability to toggle between AoS, SoA, hybrid layouts.
* Benchmarks comparing layouts, partitioning strategies, and allocators.
* Clean, instrumented architecture ready for **Week 4: multithreading and final optimization**.

---

# **DAY 1 – Quadtree Architecture (Base Class + Node Structure)**

### **Technical Tasks**

* Create `Quadtree` class implementing `ISpatialPartition`.

* Define internal node struct:

  * `float x, y` center
  * `float halfSize`
  * `std::vector<uint32_t> particleIDs`
  * `std::array<std::unique_ptr<Node>, 4> children`

* Add config:

  * maxDepth
  * maxParticlesPerNode

* Implement helper functions:

  * `bool contains(node, particlePosition)`
  * `int childIndex(node, particlePosition)`

* Write baseline tests verifying basic node division logic with synthetic positions.

### **Definition of Done**

* Node structure compiles.
* Initial tree build with no subdivision works for small sets.
* Child index logic confirmed through tests.

---

# **DAY 2 – Quadtree Build Step (Insertion + Subdivision Logic)**

### **Technical Tasks**

* Implement recursive insertion:

  * If node capacity exceeded and depth < maxDepth:

    * subdivide
    * reinsert particles from parent into children

* Implement tree clear and rebuild for each frame.

* Validate dynamic bounding box growth:

  * Optional: compute world bounds automatically from particles.

* Create visualization/debug helpers:

  * Dump quadtree structure to text.
  * Print depth distribution.

### **Definition of Done**

* Quadtree builds correctly for random particle distributions.
* Depth distribution looks reasonable.
* No infinite recursion or missing reinsertion cases.

---

# **DAY 3 – Quadtree Neighborhood Query**

### **Technical Tasks**

* Implement region query for neighbors:

  * Query node recursively if region intersects.
  * Collect particle IDs from leaf nodes + interior nodes.
  * Avoid memory allocations; use pre-reserved buffer reused during the frame.

* Add unit tests:

  * Controlled small world case where neighbors are known.
  * Edge cases: particle on boundary, deep node.

* Integrate into ParticleSystem under `PartitionMode::Quadtree`.

### **Definition of Done**

* Query returns correct sets for >98 percent randomly generated tests.
* No allocations inside query.
* No excessive recursion depth (guard depth limit).

---

# **DAY 4 – Custom Allocator (Arena / Pool Allocator)**

### **Technical Tasks**

* Design custom allocator for `ParticleContainer`:

  * Fixed-size blocks allocated up front.
  * Free-list for reuse.
  * Aligned block allocation (alignas(16)).

* Implement:

  * `allocate()`
  * `deallocate()`
  * `reset()`

* Integrate allocator with `ParticleContainer`:

  * Replace std::vector for particle storage if AoS.
  * Or implement `ParticlePool` with SoA layout arrays allocated via arena.

* Add tests:

  * Massive spawn/despawn loop.
  * Memory reuse validation.
  * No leaks or double-frees.

### **Definition of Done**

* Allocator works under stress.
* ParticleContainer uses it transparently.
* Memory reused without hitting `malloc` after warm-up.
* Unit test ensures deallocation correctly returns nodes to free list.

---

# **DAY 5 – AoS / SoA / Hybrid Memory Layout Transition + Benchmarks**

### **Technical Tasks**

* Add a compile-time switch (CMake or type alias) for layout:

  * `AOS`
  * `SOA`
  * `HYBRID` (e.g., positions/velocities in SoA, lifetime+type in AoS)

* Implement SoA layout version:

  * `std::vector<float> posX, posY, velX, velY, lifetime;`
  * Optional: struct-of-vectors wrapper for cleaner API.

* Integrate with custom allocator (arena for all arrays).

* Add benchmarks:

  * update positions (SoA vs AoS)
  * neighbor query performance
  * cache miss comparison via array iteration timing

* CSV export of performance differences.

### **Definition of Done**

* All three memory layouts compile and run.
* Benchmark proves measurable difference:

  * SoA faster in streaming updates by at least 10 to 15 percent.
* No correctness regressions.

---

# **DAY 6 – Integration Review + Partitioning vs Allocator Comparison**

### **Technical Tasks**

* Compare all combinations in benchmark:

  * AoS + Grid
  * SoA + Grid
  * AoS + Quadtree
  * SoA + Quadtree
  * NoPartition (baseline)

* Create a structured report:

  * updates per second
  * frame cost
  * memory usage
  * allocation overhead

* Add instrumentation scopes for new systems:

  * Quadtree build
  * Quadtree query
  * Allocator operations
  * SoA update loop

### **Definition of Done**

* Profiling shows clear performance characteristics.
* Documented summary ready for README.
* Engine supports selecting:

  * partitioning strategy
  * memory layout
  * allocator type