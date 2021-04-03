The following is a detailed breakdown of PUMI-PiC particle structure functionality.

# Data Access

## `get`

`get<N>` provides direct data access to the particle structure.

### Template Parameters

- `N`: An integer representing the `N`th member type of particle data.

Note: The `Slice` object contains a form of smart pointer to particle data when used with the `SellCSigma` or `CSR` particle structures. Thus, when adding large numbers of particles to a structure, care must be taken to ensure that these objects go out-of-scope and the previously-allocated particle data is released from memory.

## `parallel_for`

`particle_structs::parallel_for` interfaces with each ParticleStructure implementation to provide a way to loop through particle data. It is best used in conjunction with one or more `get` calls to particle data.

### Parameters

- `particle structure`: pointer to particle structure to loop through
- `function`: `PS_LAMBDA` function object that takes in 3 parameters:
  - `element id`: integer index of mesh element that current particle resides in
  - `particle position`: integer index of current particle position in overall structure
  - `active identifier`: integer/boolean representing if the current particle is active (1) or padding (0)
- `string identifier`: string representing parallel loop on GPU

### 

## Examples

```cpp
using T0 = int;
using T1 = double[3];
using Types = particle_structs::MemberTypes<T0, T1>;
using ExeSpace = Kokkos::DefaultExecutionSpace;
using MemSpace = ExeSpace::memory_space;
using ParticleStructure::kkLidView;
using particle_structs::lid_t;

lid_t num_elems = 5;
lid_t num_ptcls = 20;
Kokkos::TeamPolicy<ExeSpace> policy(num_elems,32);
kkLidView particles_per_element("particles_per_element",5);
Kokkos::parallel_for(num_elems,
  KOKKOS_LAMBDA(const int& i) {
    particles_per_element(i) = 4;
  });
ParticleStructure* ps = new particle_structs::CSR<Types, MemSpace>(policy, num_elems, num_ptcls, particles_per_element);

// get access to T0 and T1
auto intSlice = ps->get<0>;
auto doublesSlice = ps->get<1>;

// iterate through structure, setting values
auto setValues = PS_LAMBDA(const lid_t& elm, const lid_t& ptcl, const lid_t& mask) {
  if (mask) {
    intSlice(ptcl) = elm;
    for (int i = 0; i < 3; i++)
      doublesSlice(ptcl,i) = elm*ptcl*0.01;
  }
};
particle_structs::parallel_for(ps, setValues, "setValues");
```

# Moving / Addition and Deletion of Particle Data

# Migration

# Copying

# Visual Representation