The following is a detailed breakdown of PUMI-PiC particle structure functionality.

# Data Access

## `get`

`get<N>` provides direct data access to the particle structure.

### Template Parameters

- `N`: An integer representing the `N`th member type of particle data.

Note: The `Slice` object contains a form of smart pointer to particle data when used with the `SellCSigma` or `CSR` particle structures. Thus, when adding large numbers of particles to a structure, **care must be taken** to ensure that these objects go out-of-scope and the previously-allocated particle data is released from memory.

## `parallel_for`

`pumipic::parallel_for` interfaces with each ParticleStructure implementation to provide a way to loop through particle data. It is best used in conjunction with one or more `get` calls to particle data.

### Parameters

- `particle structure`: pointer to particle structure to loop through
- `function`: `PS_LAMBDA` function object that takes in 3 parameters:
  - `element id`: integer index of mesh element that current particle resides in
  - `particle position`: integer index of current particle position in overall structure
  - `active identifier`: integer/boolean representing if the current particle is active (1) or padding (0)
- `string identifier`: string representing parallel loop on GPU

## Examples

```cpp
using T0 = int;
using T1 = double[3];
using Types = particle_structs::MemberTypes<T0, T1>;
using ExeSpace = Kokkos::DefaultExecutionSpace;
using MemSpace = ExeSpace::memory_space;
using pumipic::lid_t;
using ParticleStructure::kkLidView;

lid_t num_elems = 5;
lid_t num_ptcls = 20;
Kokkos::TeamPolicy<ExeSpace> policy(num_elems,4);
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
auto setValues = PS_LAMBDA(const lid_t& elm, const lid_t& ptcl, const lid_t& active) {
  if (active) {
    intSlice(ptcl) = elm;
    for (int i = 0; i < 3; i++)
      doublesSlice(ptcl,i) = elm*ptcl*0.01;
  }
};
particle_structs::parallel_for(ps, setValues, "setValues");
```

# Data Manipulation

The moving of particles between mesh elements along with the addition and deletion of particles is implemented through the use of the `rebuild` member function.

## Parameters

- `new_element`: a Kokkos View of `int`s where `new_element(i)` is the element to move the particle at index `i` to. The particle can also be removed by setting this value to `-1`.
- `new_particle_elements` [optional]: a Kokkos View of `int`s where `new_particle_elements(i)` is the element to associate particle `i` in `new_particle_info` in.
- `new_particle_info` [optional]: a `pumipic::ParticleStructure::MTVs`(MemberTypeViews) containing data for new particles

## Examples

Moving/Deleting particles with rebuild:
```cpp
using T0 = int;
using T1 = double[3];
using Types = particle_structs::MemberTypes<T0, T1>;
using ExeSpace = Kokkos::DefaultExecutionSpace;
using MemSpace = ExeSpace::memory_space;
using pumipic::lid_t;
using pumipic::ParticleStructure::kkLidView;

lid_t num_elems = 5;
lid_t num_ptcls = 20;
Kokkos::TeamPolicy<ExeSpace> policy(num_elems,4)
kkLidView particles_per_element("particles_per_element",5);
Kokkos::parallel_for(num_elems,
  KOKKOS_LAMBDA(const int& i) {
    particles_per_element(i) = 4;
  });
ParticleStructure* ps = new particle_structs::CSR<Types, MemSpace>(policy, num_elems, num_ptcls, particles_per_element);

// assign new elements
// note we use capacity() being that, depending on the ParticleStructure implementation, the total size of the structure will change
kkLidView new_element("new_element",ps->capacity());
auto setNewElement = PS_LAMBDA(const lid_t& elm, const lid_t& ptcl, const lid_t& active) {
  if (active) { // technically unneeded here since inactive particles are ignored
    if (elm == 4)
      new_element(ptcl) = -1; // remove all particles in element 4
    else
      new_element(ptcl) = (elm+1); // set all other particles to move to next right element
  }
};
particle_structs::parallel_for(ps, setNewElement , "setNewElement");
ps->rebuild(new_element);
```

Adding particles with rebuild:
```cpp
using T0 = int;
using T1 = double[3];
using Types = particle_structs::MemberTypes<T0, T1>;
using ExeSpace = Kokkos::DefaultExecutionSpace;
using MemSpace = ExeSpace::memory_space;
using pumipic::lid_t;
using pumipic::ParticleStructure::kkLidView;

lid_t num_elems = 5;
lid_t num_ptcls = 20;
Kokkos::TeamPolicy<ExeSpace> policy(num_elems,4)
kkLidView particles_per_element("particles_per_element",5);
Kokkos::parallel_for(num_elems,
  KOKKOS_LAMBDA(const int& i) {
    particles_per_element(i) = 4;
  });
ParticleStructure* ps = new particle_structs::CSR<Types, MemSpace>(policy, num_elems, num_ptcls, particles_per_element);

// assign same elements
// note we use capacity() being that, depending on the ParticleStructure implementation, the total size of the structure will change
kkLidView new_element("new_element",ps->capacity());
auto setSameElement = PS_LAMBDA(const lid_t& elm, const lid_t& ptcl, const lid_t& active) {
  if (active) // technically unneeded here since inactive particles are ignored
    new_element(ptcl) = elm;
};
particle_structs::parallel_for(ps, setSameElement , "setSameElement ");

// INSERT CODE POPULATING MTV DATA

ps->rebuild(new_element, new_particle_elements, new_particle_info);
```

# Migration

Particle Migration allows one or more process to share the storage (and associated load) of all particles in a given element. This is implemented through the use of the `migrate` member function using MPI. Note that for migration to be possible, a set of global identification numbers for elements must be set at `ParticleStructure` construction. For ease-of-use `migrate` also calls the `rebuild` function since, through the process of migration, particles are being sent to other `ParticleStructure`s, thus necessitating a rebuild.

## Parameters

- `new_element`: a Kokkos View of `int`s where `new_element(i)` is the element to move the particle at index `i` to. The particle can also be removed by setting this value to `-1`.
- `new_process`: a Kokkos View of `int`s where `new_process(i)` is the rank (MPI process id) to move the particle at index `i` to. The value is ignored for particle to be removed.
- `distributor`: [INSERT DISTRIBUTOR DESCRIPTION]
- `new_particle_elements` [optional]: a Kokkos View of `int`s where `new_particle_elements(i)` is the element to associate particle `i` in `new_particle_info` in.
- `new_particle_info` [optional]: a `pumipic::ParticleStructure::MTVs`(MemberTypeViews) containing data for new particles

## Examples

```cpp
// ADD GOOD EXAMPLES (migration with all processes sharing same elements, migration with all processes with own elements, migration using distributor)
```

# Copying

# Visual Representation