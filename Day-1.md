# **DAY 1 - Technical Task**

## **Goal:**

Set up the project foundation, development environment, build system, and initial scaffolding for a high-performance C++ particle simulation library.

---

# **1. User Stories**

### **1.1. As a developer**

I want a clean and consistent project structure so that I can easily extend the particle engine and keep performance-critical code isolated and testable.

### **1.2. As a DevOps/performance engineer**

I want a CMake build with separate debug, release, and profiling configurations so that I can measure performance accurately and build quickly on any machine.

### **1.3. As a tester**

I want a working unit test framework integrated from day one so that future code can be validated with minimal setup.

---

# **2. Technical Scope**

### **Task 1 - Create project folder structure**

Create the following structure:

```
/ParticleSim
    /src
    /include/particlesim
    /tests
    /benchmarks
    /examples
    CMakeLists.txt
    README.md
```

### **Task 2 - Initialize CMake build**

CMake must:

* Require C++20
* Produce a static library `particlesim`
* Produce a test executable
* Provide build types: `Debug`, `Release`, `RelWithDebInfo`, `Profile`
* Enable warnings as errors in Debug
* Add options:

```
PARTICLESIM_ENABLE_PROFILING
PARTICLESIM_USE_SIMD
PARTICLESIM_ENABLE_ASSERTS
```

### **Task 3 - Add a testing framework**

Use **Catch2** or **GoogleTest**.

Must integrate with CMake.

Create a placeholder test file:

```
test_particle_basics.cpp
```

with:

```
REQUIRE(true);
```

### **Task 4 - Create the skeleton of the library**

Add empty interface headers (no logic yet):

```
particle.hpp
particle_system.hpp
spatial_partitioning.hpp
allocator.hpp
parallel_scheduler.hpp
profiler.hpp
```

Each file should have:

* Namespace `particlesim`
* Forward declarations where applicable
* Minimal doxygen-friendly comments

### **Task 5 - Add README with initial project overview**

Explain:

* Purpose of library
* Goals
* High-level architecture
* Planned modules
* How to build
* How to run tests

---

# **3. Definition of Done**

### **Project Structure**

* Folder layout exactly matches specification
* All expected directories are created
* `.gitignore` added (C++ + CMake template)

### **Build System**

* `cmake --build` works successfully
* Library builds with no warnings in Debug
* Release build enables `-O3` or equivalent
* Custom build type **Profile** uses flags for profiling
  (e.g., `-O2 -g -fno-omit-frame-pointer`)

### **Testing**

* Running `ctest` executes test suite
* Catch2 or GoogleTest correctly linked

### **Codebase**

* All header files exist
* Namespaces added
* Documentation comments added
* No implementation yet

### **Docs**

* README includes:

  * Overview
  * Build instructions
  * Test run instructions
  * Project roadmap sections (empty stubs allowed)

---

# **4. Example Tests/Checks for Day 1**

Although Day 1 has no logic, these checks ensure everything is solid:

### **Build checks**

* Build Debug
* Build Release
* Build Profile
* Run test executable

### **Code style checks**

* Headers include include guards or `#pragma once`
* Namespace structure compiles
* No circular includes

---

# **5. Stretch Goals (Optional if time remains)**

* Set up **clang-format** with a `.clang-format` file
* Add **precompiled headers** to speed up build
* Add **CPM.cmake** or **FetchContent** for dependency management
* Configure **sanitizers**:

  * AddressSanitizer
  * UndefinedBehaviorSanitizer