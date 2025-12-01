## **Goal:**

Design and implement the core data model for particles and create a baseline, single-threaded particle updater with predictable memory layout and deterministic behavior.

This lays the foundation for later optimizations (SIMD, SoA, allocators, threading).

---

# **1. User Stories**

### **1.1. As a simulation engine developer**

I want a clear particle representation and a baseline update loop so that I can build advanced optimizations on top of a correct and deterministic reference implementation.

### **1.2. As a performance engineer**

I want the particle memory to be contiguous so that I can later measure improvements from SIMD, cache locality, and custom allocators.

### **1.3. As a tester**

I want deterministic results so I can write unit tests ensuring the physics behaves the same every time.

---

# **2. Tasks**

## **Task 1 - Define the particle structure clearly**

Expand `Particle` into a small physics object.

### Required fields:

```
position: (x, y)
velocity: (vx, vy)
acceleration: (ax, ay)
lifetime: float
alive: bool
```

### Required operations:

* Reset()
* Update(dt)
* Kill()

No virtual functions. POD-friendly. Should be trivially copyable.

---

## **Task 2 - Implement the baseline ParticleSystem**

Modify `ParticleSystem` to include:

### **Internals**

* `std::vector<Particle>` storage (AoS layout for now)
* Reserve capacity in constructor (default 10k)
* Methods:

```
size_t add_particle(const Particle&);
void update(float dt);
const std::vector<Particle>& particles() const;
```

### **Update logic**

For each alive particle:

```
vx += ax * dt
vy += ay * dt
x  += vx * dt
y  += vy * dt
lifetime -= dt
if (lifetime <= 0) alive = false
```

### **Stability requirements**

* No memory reallocations during update
* No iterator invalidation issues
* No removal-while-iterating deletion yet (that’s for Day 5)
* Keep behavior strictly deterministic

---

## **Task 3 - Add unit tests for particle update**

Create `tests/test_particle_update.cpp`.

### Required tests:

#### **Test 1 - Basic physics integration**

Given:

```
p.x = 0, p.vx = 1
dt = 1
```

Expect:

```
x == 1
```

#### **Test 2 - Acceleration affects velocity**

Given:

```
vx = 0, ax = 10
dt = 0.5
```

Expect:

```
vx == 5
```

#### **Test 3 - Lifetime expiration**

```
lifetime = 1, dt = 2
alive == false
```

#### **Test 4 - ParticleSystem update applies to all particles**

Add 2 particles. After update, both must change.

---

## **Task 4 - Add an example application (console)**

Create a small example in `/examples/basic_update.cpp`.

### Example must:

* Create a ParticleSystem with capacity 1k
* Add 3 particles
* Run 10 steps of update
* Print final positions to stdout

This will be used later for profiling, so keep it simple.

---

# **3. Definition of Done**

### **Particle**

* Has all required fields
* Has deterministic update behavior
* Has no dynamic allocation
* Is trivially copyable (check with `static_assert(std::is_trivially_copyable_v<Particle>)`)

### **ParticleSystem**

* Stores particles in a contiguous vector
* update(dt) updates all alive particles
* add_particle() returns index and does not reallocate if reserved
* No warnings in Debug mode

### **Tests**

* All tests pass
* Tests cover at least:

  * integration
  * acceleration
  * lifetime
  * system update

### **Example App**

* Compiles
* Runs
* Demonstrates particle movement

---

# **4. Project File Changes**

### New files:

```
src/particle.cpp (optional but preferred)
src/particle_system.cpp (expand)
tests/test_particle_update.cpp
examples/basic_update.cpp
```

### Modified:

```
include/particlesim/particle.hpp
include/particlesim/particle_system.hpp
CMakeLists.txt (add example target)
```

---

# **5. Stretch Goals (optional 1 hour)**

* Add `reserve()` to ParticleSystem constructor as a parameter
* Validate no reallocation using debug asserts
* Add compile-time flag to enable/disable particle acceleration
* Add hash-based identity for particles (future removal patterns)
