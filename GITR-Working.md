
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

<pre>
* Geometry hash [as given [here](https://github.com/SCOREC/uGITR/wiki/GITR-Geometry-Structure) information from the configuration file is used to create the hash [arrays](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L406)
    sim::Array<int> nR_closeGeom(nHashes,0);
    sim::Array<int> nY_closeGeom(nHashes,0);
    sim::Array<int> nZ_closeGeom(nHashes,0);
    sim::Array<int> nHashPoints(nHashes,0);
    sim::Array<int> n_closeGeomElements(nHashes,0);

Get these values from file for each (1 or 2) of the hashes in the array. 
Example(nR = 600; nZ = 900; n = 10;)

</pre>