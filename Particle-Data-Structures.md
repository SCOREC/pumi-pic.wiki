The following are descriptions of the current implementations of the `ParticleStructure` interface. Note that all structures allocate at least 5% extra space to reduce the number of structure re-allocations. However, this percentage can be changed using each structure's associated `Input` constructor.

# Compressed Sparse Row (CSR)

<img src="https://github.com/SCOREC/pumi-pic/wiki/images/particle_structures_csr.png" width="750">

Compressed Sparse Row (CSR) uses the [compressed sparse row format](https://en.wikipedia.org/wiki/Sparse_matrix#Compressed_sparse_row_(CSR,_CRS_or_Yale_format)) to store particle data.

## Parameters

- `policy`: `Kokkos::TeamPolicy` where `policy.team_size()` is used to determine the thread team size for `parallel_for` loops
- `num_elements`: `int` number of mesh elements
- `num_particles`: `int` total initial number of particles
- `particles_per_element`: `Kokkos::View<int>` where `particles_per_element(i)` is the initial number of particles in element `i`
- `element_gids`: `Kokkos::View<long int>` where `element_gids(i)` is the global id of element `i`
- `new_particle_elements`: [OPTIONAL] `Kokkos::View<int>` where `new_particle_elements(i)` is the index of the element to associate particle `i` in `new_particle_info`
- `new_particle_info`: [OPTIONAL] a `pumipic::ParticleStructure::MTVs` (MemberTypeViews) containing data for new particles

## Construction

CSR's initial parameters can be set directly through the use of its constructor.

```

```

CSR's initial parameters can also be set indirectly through the use of a separate `CSR_Input` class. This allows for easy copying of parameters to multiple CSR structures and editing of extra padding to be allocated.

```
[Not currently implemented]
```


# Sell-C-Sigma (SCS)

<img src="https://github.com/SCOREC/pumi-pic/wiki/images/particle_structures_scs.png" width="750">

Sell-C-Sigma (SCS) uses a rotated and sorted CSR-format structure to store particle data.

## Parameters

- `policy`: `Kokkos::TeamPolicy`
- `sigma`:
- `vertical_size`:
- `num_elements`: `int` number of mesh elements
- `num_particles`: `int` total initial number of particles
- `particles_per_element`: `Kokkos::View<int>` where `particles_per_element(i)` is the initial number of particles in element `i`
- `element_gids`: `Kokkos::View<long int>` where `element_gids(i)` is the global id of element `i`
- `new_particle_elements`: [OPTIONAL] `Kokkos::View<int>` where `new_particle_elements(i)` is the index of the element to associate particle `i` in `new_particle_info`
- `new_particle_info`: [OPTIONAL] a `pumipic::ParticleStructure::MTVs` (MemberTypeViews) containing data for new particles

## Construction

SCS's initial parameters can be set directly through the use of its constructor.

```

```

SCS's initial parameters can also be set indirectly through the use of a separate `SCS_Input` class. This allows for easy copying of parameters to multiple SCS structures and editing of extra padding to be allocated.

```

```


# CabanaM (CabM)
<img src="https://github.com/SCOREC/pumi-pic/wiki/images/particle_structures_cabm.png" width="750">

CabanaM (CabM) uses a [Cabana AoSoA](https://github.com/ECP-copa/Cabana/wiki/AoSoA) to store particle data, and uses a CSR-style offset array to denote which SoAs are allocated for which mesh element. 

## Parameters

- `policy`: `Kokkos::TeamPolicy`
- `num_elements`: `int` number of mesh elements
- `num_particles`: `int` total initial number of particles
- `particles_per_element`: `Kokkos::View<int>` where `particles_per_element(i)` is the initial number of particles in element `i`
- `element_gids`: `Kokkos::View<long int>` where `element_gids(i)` is the global id of element `i`
- `new_particle_elements`: [OPTIONAL] `Kokkos::View<int>` where `new_particle_elements(i)` is the index of the element to associate particle `i` in `new_particle_info`
- `new_particle_info`: [OPTIONAL] a `pumipic::ParticleStructure::MTVs` (MemberTypeViews) containing data for new particles

## Construction

CabM's initial parameters can be set directly through the use of its constructor.

```

```

CabM's initial parameters can also be set indirectly through the use of a separate `CabM_Input` class. This allows for easy copying of parameters to multiple CabM structures and editing of extra padding to be allocated.

```

```