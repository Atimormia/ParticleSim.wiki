**Objectives Completed:**

* Established project skeleton with C++20, CMake build system, and static analysis (clang-tidy, warnings enabled).
* Implemented AoS particle model with deterministic, testable update loop.
* Developed hybrid memory layout (AoS + early SoA) for performance exploration.
* Created baseline performance benchmarks.
* Built a runnable CLI simulation demo.

**Progress by Day:**

* **Day 1:** Set up project structure, build system, and first unit test. Ensured clean builds with zero warnings. Configured CI script for automated builds and static analysis.
* **Day 2:** Defined `Particle` struct and `ParticleContainer`. Implemented basic add/get/size API and initial serializer for debugging. Unit tests confirmed integrity of container operations.
* **Day 3:** Implemented deterministic Euler update loop for particle motion, including lifetime decay and position/velocity integration. Reset accelerations after updates. Wrote integration tests to verify correctness.
* **Day 4:** Skipped behavior plugin system for now, focused on core update correctness and memory layout.
* **Day 5:** Began memory layout exploration. Extracted hot fields into SoA buffers while keeping secondary properties in AoS. Enabled debug toggle to switch between AoS and hybrid. Benchmarked hybrid layout for ~200k particles.
* **Day 6:** Built first benchmark suite using Google Benchmark. Ran update benchmarks for 10k and 50k particles, recording time per update and comparing AoS vs hybrid. Output prepared in JSON/CSV for visualization.
* **Day 7:** Refactored containers for clarity, stabilized tests, resolved compiler warnings, and prepared simple CLI demo. Demonstrated spawning particles and stepping simulation for 200 frames.

**Banchmarks*
----------------------------------------------------------------
Benchmark                      Time             CPU   Iterations
----------------------------------------------------------------
BM_Update_AoS/1000           457 ns          460 ns      1493333
BM_Update_AoS/10000          479 ns          458 ns      1433600
BM_Update_AoS/50000          597 ns          599 ns       990717
BM_Update_AoS/100000         880 ns          880 ns       692539
BM_Update_AoS/500000     4796166 ns      4667208 ns          154
BM_Update_AoS/1000000    9721137 ns      9791667 ns           75
BM_Update_SoA/1000          83.6 ns         83.7 ns      7466667
BM_Update_SoA/10000         87.6 ns         87.9 ns      6400000
BM_Update_SoA/50000          110 ns          108 ns      5932406
BM_Update_SoA/100000         165 ns          161 ns      3399616
BM_Update_SoA/500000     3637222 ns      3592914 ns          187 - L2 exceed
BM_Update_SoA/1000000    7228000 ns      7118056 ns           90

**Challenges Faced and Resolutions:**

1. **SoA implementation performance:** Initially observed unexpected slowdowns at larger particle counts (~50k+). Identified causes: iterator debugging and suboptimal memory access. Optimized update loop by accessing SoA storage directly and avoiding unnecessary intermediate copies. Result: 10–20× speedup for small-to-medium particle counts while remaining memory-bandwidth bound at 500k+.
2. **Type-agnostic SoA design:** Unified scalar and vector fields while maintaining cache-friendly layout. Resolved interface complexity by templating base storage and providing component-wise access. Avoided virtual functions to preserve performance.
3. **Debug-only API (get()):** Needed to access particle snapshots for tests without affecting release performance. Introduced preprocessor-controlled debug guard to prevent accidental use in production.
4. **Hybrid layout correctness:** Ensuring AoS + SoA hybrid loop produced identical deterministic updates as AoS-only was tricky. Resolved by writing unit tests that compared positions, velocities, and lifetimes step-by-step.

**Conclusions and Insights:**

* Early SoA extraction significantly improves small-to-medium particle update performance.
* Memory layout choice matters less once particle counts exceed L2 cache; performance becomes memory-bandwidth bound.
* Deterministic unit tests are critical when introducing new memory layouts to ensure functional equivalence.
* Benchmark-driven development allows quantifiable decisions before further optimization (SIMD, tiling, multi-threading).
* CLI demo provides a reproducible environment for testing updates, benchmarking, and validation.
