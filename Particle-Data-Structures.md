The following are descriptions of the current implementations of the `ParticleStructure` interface. Note that all structures allocate at least 5% extra space to reduce the number of structure re-allocations. However, this percentage can be changed using each structure's associated `Input` constructor.

# Compressed Sparse Row (CSR)

<img src="https://github.com/SCOREC/pumi-pic/wiki/images/particle_structures_csr.png" width="750">

Compressed Sparse Row (CSR) uses the [compressed sparse row format](https://en.wikipedia.org/wiki/Sparse_matrix#Compressed_sparse_row_(CSR,_CRS_or_Yale_format)) to store particle data.

## Parameters

- `policy`: 
- `num_elements`:
- `num_particles`:
- `element_gids`:
- `particle_elements`: [OPTIONAL]
- `particle_info`: [OPTIONAL]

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

- `policy`: 
- `sigma`:
- `vertical_size`:
- `num_elements`:
- `num_particles`:
- `element_gids`:
- `particle_elements`: [OPTIONAL]
- `particle_info`: [OPTIONAL]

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

- `policy`: 
- `num_elements`:
- `num_particles`:
- `element_gids`:
- `particle_elements`: [OPTIONAL]
- `particle_info`: [OPTIONAL]

## Construction

CabM's initial parameters can be set directly through the use of its constructor.

```

```

CabM's initial parameters can also be set indirectly through the use of a separate `CabM_Input` class. This allows for easy copying of parameters to multiple CabM structures and editing of extra padding to be allocated.

```

```