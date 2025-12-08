# **WEEK 2 - Spatial Partitioning + First Architecture Expansion**


# **WEEK 2 GOAL RESULT**

* Fully functional Uniform Grid spatial partitioning.
* Correctness validated with tests.
* Integrated into simulation update.
* Benchmarks proving the benefit.
* Early performance metrics you will compare later to parallel and allocator optimizations.
* Clean architecture ready for Quadtree implementation in Week 3.

---

# **DAY 1 - Spatial Partitioning Interface (Base API + Integration Points)**

### **Technical Tasks**

* Create `ISpatialPartition` interface:

  * `void build(const ParticleContainer& container)`
  * `std::span<const uint32_t> queryNeighborhood(uint32_t particleID)`
  * `void clear()`

* Register partitioning mode inside `ParticleSystem`:

  * Add field `std::unique_ptr<ISpatialPartition> partition;`
  * Add setter: `void setPartitioning(PartitionMode mode)`
  * Add enum for modes: `None`, `UniformGrid`, `Quadtree`.

* Integrate build step into update:

  * After forces are applied but before collision/neighbor queries.

* Add placeholder implementation `NoPartition` that returns an empty span.

### **Definition of Done**

* ParticleSystem compiles and allows switching partitioning mode.
* NoPartition returns empty neighbor sets with zero overhead.
* Unit test ensures interface calls don't change particle count or state.

---

# **DAY 2 - Uniform Grid Data Structure (Core Layout + Memory model)**

### **Technical Tasks**

* Implement struct `UniformGrid`:

  * Grid resolution chosen based on world bounds.
  * Fixed cell size (configurable).
  * Backing memory: `std::vector<std::vector<uint32_t>> buckets`.

* Implement helper:

  * `uint32_t toCellIndex(float x, float y)` with bounds checking.
  * `void resizeGrid()` based on new world size.

* Add config struct:

  * `cellSize`
  * `gridWidth`
  * `gridHeight`

* Write standalone unit tests for:

  * Conversion from world position to cell index.
  * Grid resizing logic.

### **Definition of Done**

* UniformGrid builds without integration.
* Correct cell mapping validated in tests.
* Binning works with simple controlled inputs.

---

# **DAY 3 - Building the Grid Per Frame (Integration Into Main Loop)**

### **Technical Tasks**

* Implement `build(container)`:

  * Clear all buckets.
  * For each particle:

    * Compute its cell index.
    * Push particle ID into bucket.

* Add simple neighbor query:

  * Query cell of particle.
  * Return bucket contents as span.

* Integrate build call into ParticleSystem::update:

  * Only when partitioning mode is UniformGrid.

### **Definition of Done**

* Engine runs with UniformGrid enabled.
* Update cost increases but stays reasonable for small particle counts.
* Simple correctness test: verify that particles in same cell are returned.

---

# **DAY 4 - Neighborhood Query Expansion (Cell Adjacency)**

### **Technical Tasks**

* Extend query logic:

  * Return particle IDs from 8 neighboring cells around the target.
  * Require 2D indexing math:

    * cell_x ± 1
    * cell_y ± 1

* Add safety checks for world bounds.

* Add unit tests for adjacency correctness:

  * Particles in diagonally adjacent cells must appear in neighbor list.
  * Particles far away must not.

### **Definition of Done**

* Query returns all correct neighbors within 1-cell radius.
* Boundary cases (edges/corners) handled correctly.
* No allocations inside query method.

---

# **DAY 5 - Performance Benchmarking + Debug Visualization Helpers**

### **Technical Tasks**

#### **Benchmarks**

* Add benchmark suite entries:

  * Build-only cost for UniformGrid with increasing particle counts.
  * Query cost benchmark:

    * Random particle ID sampling.
    * Full iteration over particle set.

* Compare NoPartition vs UniformGrid for 50k, 100k, 200k particles.

#### **Debug Visualization Helpers** (no full renderer)

* Add debug print helpers:

  * Dump grid occupancy per row/column.
  * Dump neighbor list for a given particle ID.
* Add CSV export for:

  * bucket sizes
  * average neighbors
  * max bucket occupancy

This helps validate correctness without graphics.

### **Definition of Done**

* Benchmarks run and produce measurable build and query times.
* CSV export files created and readable in spreadsheet software.
* Debug dumps confirm correct cell population visually.

---

# **DAY 6 - Review, Refactor, Error Handling, Robustness**

### **Technical Tasks**

* Add assertions:

  * Grid bounds.
  * Cell index conversion.
  * Partition pointer availability.
* Add compile-time toggle for:

  * Partitioning enabled/disabled.
* Add comments, Doxygen-style documentation.
* Refactor ParticleSystem::update into:

  * applyForces
  * integrate
  * buildPartition
  * neighborWork
  * cleanup

### **Definition of Done**

* Code compiles cleanly with clang-tidy checks.
* No warnings in partition logic.
* Partitioning isolated cleanly for future Quadtree work.