## **Objectives**

* Design and implement the fundamental math type for the simulation: `Vector2D`.
* Define the `Particle` structure with all essential fields.
* Implement minimal physics helpers (accumulating forces, updating values).
* Verify correctness through unit tests.
* Ensure everything compiles and fits into the repository structure from Day 1.

---

# **User Stories**

### **User Story 1 - Developer: Vector math**

As a **simulation developer**, I need a compact and efficient 2D vector type so I can manipulate particle positions, velocities, and forces without repeating coordinate arithmetic throughout the codebase.

### **User Story 2 - Developer: Particles**

As a **simulation developer**, I want a `Particle` type that stores all essential per-particle data in a predictable, cache-friendly format, so I can run updates efficiently and prepare the system for future optimizations.

### **User Story 3 - Tester: Correctness**

As a **developer writing tests**, I need unit tests that verify basic vector math and particle initialization so errors are caught early in the project.

---

# **Technical Requirements**

## **1. Implement `Vector2D`**

Create a lightweight math type in `src/math/vector2d.hpp`.

**Requirements:**

* Two floats: `x`, `y`
* Trivial and constexpr-friendly
* Inline arithmetic:

  * `+`, `-`, `*` (scalar)
  * `+=`, `-=`
* Utility functions:

  * `zero()` static method
  * Optional: `length_squared()`, but skip normalization until later
* No dynamic memory
* No dependencies
* Optimized for inlining

**Memory layout:**
`sizeof(Vector2D)` must be exactly `8` bytes.

---

## **2. Implement `Particle` struct**

Location: `src/core/particle.hpp`

**Fields:**

* `Vector2D position`
* `Vector2D velocity`
* `Vector2D acceleration`
  (used to accumulate forces before integration)
* `float mass`
  (default: 1.0)
* Optional: `uint32_t id` (useful for debugging)

**Behavior:**

* Default constructor: zeros everywhere except `mass`
* Optional constructor for explicit initialization
* Member function:

  ```cpp
  void applyForce(const Vector2D& f) {
      acceleration += f * (1.0f / mass);
  }
  ```

---

## **3. Setup Unit Tests**

Location: `tests/test_vector2d.cpp`, `tests/test_particle.cpp`.

**Vector2D Tests:**

* Default construction yields (0,0)
* Addition and subtraction work for simple values
* Scalar multiplication produces correct result
* Compound assignment operators update the vector correctly

**Particle Tests:**

* Default construction creates zeroed vectors and mass=1
* applyForce() modifies acceleration correctly
* If you set velocity manually, verify that its components are correct

---

## **4. Compile and Run Tests**

Use CMake configuration from Day 1.

Steps:

1. Add new files to `CMakeLists.txt`
2. Build debug configuration:

   ```
   mkdir -p build/debug
   cd build/debug
   cmake -DCMAKE_BUILD_TYPE=Debug ../..
   make -j
   ```
3. Run tests:

   ```
   ctest --output-on-failure
   ```

Everything must pass.

---

# **Definition of Done**

* `Vector2D` is implemented, header-only, trivial, inline, and documented.
* `Particle` struct is implemented with correct fields and a force integration method.
* All unit tests for both types are written and passing.
* Build succeeds in Debug mode with no warnings.
* Code follows consistent naming and directory structure from Day 1.
* No TODOs left unresolved in the code.
* All files are committed with a clear git message:
  *“Add Vector2D math type and Particle structure with basic tests.”*