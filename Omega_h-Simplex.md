
![Omega_h element ordering](https://github.com/SCOREC/GITRm-docs/blob/master/images/omega_h_simplex.png)

Omega_h_refine_topology.hpp says

    The triangle-of-tet-to-vertices template
    specifies all triangles curling outward
    (such that implicit face derivation orients all surface
    faces outward), while the tet-to-vertices convention
    has the bottom face curling inward for consistency
    with Gmsh, PUMI, Simmetrix, etc.
    rather than break either of those two compatibilities,
    we will remember to flip the triangle here to get
    the right orientation for new tets

But this is wrong, not only bottom face has inward orientation !