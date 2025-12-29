# **WEEK 1 SUMMARY**

* Full project skeleton
* Particle model + behavior system
* Deterministic, tested update loop
* Hybrid memory model (AoS + early SoA)
* Baseline performance benchmarks
* A runnable CLI simulation demo

## **DAY 1 – Project Setup and Tooling**

**Goals:** Establish build system, directory structure, static analysis, and first unit test.

**Tasks:**

* Initialize repository structure:

  * `/src`, `/include`, `/tests`, `/benchmarks`, `/scripts`
* CMake project setup:

  * Enable C++20/23
  * Add basic `particle_sim` target
  * Add GoogleTest or Catch2
* Add clang-tidy and compiler warnings (`-Wall -Wextra -Wpedantic`)
* Create CI script (GitHub Actions or local script)
* Implement first trivial test (sanity build test)

**Definition of Done:**

* Project builds with no warnings.
* Static analysis configured.
* One test runs successfully.

---

## **DAY 2 – Particle Data Model (AoS Version 1)**

**Goals:** Define initial Particle struct and simple container.

**Tasks:**

* Create `Particle` struct with:

  * position, velocity, acceleration
  * lifetime
  * type enum
* Implement `ParticleContainer` (std::vector backing)
* Add basic access API: `addParticle`, `getParticles`, `size()`
* Add initial serializer for debugging: print particle values

**Definition of Done:**

* Container supports adding and iterating particles.
* Unit tests verify properties and integrity.

---

## **DAY 3 – Basic Update Loop**

**Goals:** Implement Euler integration and lifetime update.

**Tasks:**

* Implement `update(float dt)` inside `ParticleSystem`
* Update position, velocity, apply acceleration, reduce lifetime
* Reset acceleration after integration
* Add world bounds or no-op boundaries
* Add unit tests covering integration logic

**Definition of Done:**

* Physically correct Euler update.
* Lifetime expiration handled.
* All integration tests pass.

---

## **DAY 4 – Behavior Plugin System (Phase 1)**

**Goals:** Introduce extensible forces/behaviors via interface.

**Tasks:**

* Create `IBehavior` interface:

  * `void apply(Particle&, float dt)`
* Default behaviors:

  * Constant gravity
  * Drag/damping
* Add registration API:

  * `addBehavior(std::unique_ptr<IBehavior>)`

**Definition of Done:**

* Particles update with multiple behaviors.
* Test verifies behavior ordering and effect.

---

## **DAY 5 – Memory Layout Exploration & Hybrid Model**

**Goals:** Prepare transition from AoS to hybrid AoS+SoA.

**Tasks:**

* Profile simple update with ~200k particles (baseline).
* Extract hot fields into SoA buffers:

  * `float* posX`, `posY`, `velX`, `velY`
* Keep secondary properties in AoS
* Implement debug toggle: switch between AoS and Hybrid

**Definition of Done:**

* Engine can run in two layouts.
* Benchmark logs performance difference.

---

## **DAY 6 – Basic Benchmark Suite**

**Goals:** Build your first repeatable benchmarks.

**Tasks:**

* Add benchmarking target (Google Benchmark or custom)
* Benchmark tests:

  * Update with 100k
  * Update with 500k
  * Behavior cost measurement
* Write CSV/JSON output

**Definition of Done:**

* At least 3 benchmark scenarios.
* JSON/CSV output ready for graphs.

---

## **DAY 7 – Sunday Work Session: Refactor and Stabilize**

**Goals:** Cleanup, fix warnings, stabilize tests, prepare for Week 2.

**Tasks:**

* Resolve all clang-tidy warnings
* Write README with architecture overview
* Refactor containers for clarity
* Add a simple command-line demo:

  * spawn particles
  * run 200 steps
  * print every 20 frames

**Definition of Done:**

* Clean build, clean tests.
* Initial demo executable works.