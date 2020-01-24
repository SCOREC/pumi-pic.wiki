### Omega_h element ordering

Omega_h_refine_topology.hpp says

```
    The triangle-of-tet-to-vertices template specifies all triangles curling outward (such that implicit face 
    derivation orients all surface aces outward), while the tet-to-vertices convention as the bottom face 
    curling inward for consistency ith Gmsh, PUMI, Simmetrix, etc. rather than break either of those two 
    compatibilities, we will remember to flip the triangle here to get the right orientation for new tets.
```

But all the faces in pumi have counter-clockwise vertex ordering when viewed from outside the tet, means outward orientation !

### Ref: PUMI ordering
![Pumi element ordering](https://github.com/SCOREC/GITRm-docs/blob/master/images/ordering_pumi.png)

The above figure is god for Omega_h.
Not sure if the opposite_template use is right.

Face vertices are in counter-clockwise order.
![Omega_h element ordering](https://github.com/SCOREC/GITRm-docs/blob/master/images/omega_h_simplex.png)


### gmsh
It seems the ordering is different. The face ordering is clockwise.

http://gmsh.info/doc/texinfo/gmsh.html#Node-ordering

     Tetrahedron:                          Tetrahedron10:
                      v
                    .
                  ,/
                 /
               2                                     2
             ,/|`\                                 ,/|`\
           ,/  |  `\                             ,/  |  `\
         ,/    '.   `\                         ,6    '.   `5
       ,/       |     `\                     ,/       8     `\
     ,/         |       `\                 ,/         |       `\
    0-----------'.--------1 --> u         0--------4--'.--------1
     `\.         |      ,/                 `\.         |      ,/
        `\.      |    ,/                      `\.      |    ,9
           `\.   '. ,/                           `7.   '. ,/
              `\. |/                                `\. |/
                 `3                                    `3
                `\.
                   ` w