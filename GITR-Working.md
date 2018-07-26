
* Magnetic field (br, bt, bz) is stored in a grid. see [here](https://github.com/SCOREC/uGITR/wiki/GITR-BField-structure)


* Geometry array  of ['boundaries'](https://github.com/ORNL-Fusion/GITR/blob/master/include/Boundary.h#L26) is created and geometry [data](https://github.com/SCOREC/uGITR/wiki/GITR-Geometry-Structure) is [imported](https://github.com/ORNL-Fusion/GITR/blob/master/src/utils.cpp#L438) to the [array](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L281). The 'surfaces' are counted, if it is marked so in the input file.

Boundary members are pre-set 
<pre>
    #if USE3DTETGEOM > 0
      const int nBoundaryMembers = 38;
    #else
      const int nBoundaryMembers = 36;
</pre>


* Surfaces [array](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L373) is created using the number of surfaces counted above and info from configuration file:
  
<pre>
surfaces = 
{
    useMaterialSurfaces=1;
    flux = 
    {
        nE=200;
        E0 = 0.0;
        E = 1000.0;
        nA = 30;
        A0 = 0.0;
        A = 90.0;
    }
}
</pre>

* Geometry hash information from the configuration file is used to create the hash [arrays](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L406)

<pre>
#/examples/operatorTests/singleParticleMotion/gyroMotion/input/gitrInput.cfg
geometry_hash = 
{
        fileString = "profiles.nc";
        gridNrString = "nX_hash";
        gridNyString = "nY_hash";
        gridNzString = "nZ_hash";
        nearestNelementsString = "nN_hash";
        gridRString = "gridx_hash";
        gridYString = "gridy_hash";
        gridZString = "gridz_hash";
        closeGeomString = "geomHash3d";

</pre>