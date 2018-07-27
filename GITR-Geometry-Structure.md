### Geometry
In [gitrInput.cfg](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3Dgeom/input/gitrInput.cfg) file, the geometry part specifies the filename to search for.
<pre>
geometry = 
{
    fileString = "gitrGeometry.cfg";
}
</pre>

The [geometry file](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3Dgeom/input/gitrGeometry.cfg) contains:
<pre>
geom = 
{ 
   x1 = [1.0,1.0,1.0,1.0,2.0,2.0,1.0,1.0,1.0,1.0,1.0,1.0 ] 
   y1 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1 ] 
   z1 = [0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,0.0,0.0 ] 
   x2 = [2.0,1.0,2.0,1.0,2.0,2.0,1.0,1.0,2.0,1.0,2.0,1.0 ] 
   y2 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,1.0e-1,-1.0e-1,1.0e-1,-1.0e-1,-1.0e-1,1.0e-1,-1.0e-1,1.0e-1 ] 
   z2 = [0.0,1.0,0.0,1.0,0.0,1.0,0.0,0.0,1.0,1.0,0.0,0.0 ] 
   x3 = [2.0,2.0,2.0,2.0,2.0,2.0,1.0,1.0,2.0,2.0,2.0,2.0 ] 
   y3 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1 ] 
   z3 = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,0.0 ] 
   a = [0.0,0.0,0.0,0.0,2.0e-1,-2.0e-1,2.0e-1,0.0,0.0,0.0,0.0,0.0 ] 
   b = [-1.0,1.0,-1.0,1.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0 ] 
   c = [0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,2.0e-1,-2.0e-1,2.0e-1,-2.0e-1 ] 
   d = [-1.0e-1,1.0e-1,1.0e-1,-1.0e-1,-4.0e-1,4.0e-1,-2.0e-1,-0.0,-2.0e-1,2.0e-1,-0.0,-0.0 ] 
   plane_norm = [1.0,1.0,1.0,1.0,2.0e-1,2.0e-1,2.0e-1,0.0,2.0e-1,2.0e-1,2.0e-1,2.0e-1 ] 
   BCxBA = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,1.0,1.0,1.0,1.0 ] 
   CAxCB = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,1.0,1.0,1.0,1.0 ] 
   area = [5.0e-1,5.0e-1,5.0e-1,5.0e-1,1.0e-1,1.0e-1,1.0e-1,0.0,1.0e-1,1.0e-1,1.0e-1,1.0e-1 ] 
   Z = [23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,0.0 ]
   surface = [1,1,1,1,1,1,1,1,1,1,1,1,0]
   theta0=0.0;
   theta1=0.0;
   periodic=0;
}

Another example data from /iter/iter_milestone/3d/input/iterRefinedTest.cfg

geom = 
   x1 = [5.266749e+00,5.284369e+00,5.266746e+00, ..
   y1 = [4.997250e-04,5.016330e-04, ..
   z1 = [-4.265698e+00,-4.283324e+00,..
   x2 = [5.274171e+00,5.266746e+00,..
   y2 = [5.002040e-04,3.825860e-02,...
   z2 = [-4.275962e+00,-4.265698e+00, ..
   x3, y3, z3
    a = [-6.797010e-10,-6.655378e-04, ..
    b = [2.510670e-05,-7.050400e-08, .
    c = [6.801800e-10,-6.652735e-04,
    d = [-6.065188e-09,6.673654e-04, 
   plane_norm = [2.510670e-05,9.410257e-04,
   BCxBA = [1.000000e+00,1.000000e+00,
   CAxCB =..
   area = [1.255335e-05,4.705128e-04,   
   Z = [74.000000,74.000000,
   surface = [0,1,1,0,
   periodic = 1;
   theta0 = 0.0;
   theta1 = 0.116355284
</pre>

***
### Geometry Hash
<pre>
From [config file](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3DgeomVertex/input/gitrInput.cfg)
geometry_hash = 
{
        nHashes = 2;
        hashX0 = [0.75, 0.5];
        hashX1 = [2.25, 2.5];
        hashY0 = [-0.11, -0.11];
        hashY1 = [0.11, 0.11];
        hashZ0 = [0.5, -0.1];
        hashZ1 = [1.2, 0.5];
        nR_closeGeom = [5,12];
        nY_closeGeom = [10,10];
        nZ_closeGeom = [7,14] ;
        n_closeGeomElements = [5,10];
        fileString = "profiles.nc";
        gridNrString = "nX_hash";
        gridNyString = "nY_hash";
        gridNzString = "nZ_hash";
        nearestNelementsString = "nN_hash";
        gridRString = "gridx_hash";
        gridYString = "gridy_hash";
        gridZString = "gridz_hash";
        closeGeomString = "geomHash3d";
}

Another from [this](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3DgeomHash/input/gitrInput.cfg)

geometry_hash = 
{
        nHashes = 1;
        hashX0 = 0.8;
        hashX1 = 2.2;
        hashY0 = -1.2;
        hashY1 = 1.2;
        hashZ0 = -0.2;
        hashZ1 = 1.2;
        nR_closeGeom = 20;
        nY_closeGeom = 30;
        nZ_closeGeom = 20;
        n_closeGeomElements = 6;
        fileString = "geomHash0.nc";
        gridNrString = "nR";
        gridNyString = "nY";
        gridNzString = "nZ";
        nearestNelementsString = "n";
        gridRString = "gridR";
        gridYString = "gridY";
        gridZString = "gridZ";
        closeGeomString = "hash";
}

NOTE:  No "nR" found as string name, but there is as value in config w.r.t fieldCfgString+"nR" in importHashNs(..)


The hash file (profiles.nc in the first example) has data:

dimensions:
        nR = 600 ;
        nZ = 900 ;
        n = 10 ;
variables:
        float gridR(nR) ;
        float gridZ(nZ) ;
        int hash(nR, nZ, n) ;

data:

 gridR = 1, 1.002504, 1.005008, 1.007513, 1.010017, 1.012521, 1.015025, 
--
    2.489983, 2.492487, 2.494992, 2.497496, 2.5 ;

 gridZ = -1.5, -1.496663, -1.493326, -1.489989, -1.486652, -1.483315, 
--
    1.483315, 1.486652, 1.489989, 1.493326, 1.496663, 1.5 ;

 hash =
  82, 81, 83, 84, 80, 79, 78, 75, 76, 77,
--
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;
}
</pre>

### Sheath Geometry
<pre>

dimensions:
        nR = 500 ;
        nY = 1 ;
        nZ = 700 ;
        n_ = 10 ;
variables:
        double gridR(nR) ;
        double gridZ(nZ) ;
        int hash_sheath(nR, nZ, n_) ;

data:

 gridR = 1, 1.00300598144531, 1.00601208209991, 1.00901806354523, 
--
    2.49098205566406, 2.49398803710938, 2.49699401855469, 2.5 ;

 gridZ = -1.5, -1.49613738059998, -1.49227464199066, -1.48841202259064, 
--
    1.19613718986511, 1.20000004768372 ;

 hash_sheath =
  97, 98, 96, 99, 100, 95, 94, 93, 92, 91,
--
  54, 55, 53, 56, 57, 52, 58, 59, 51, 60 ;
}
</pre>