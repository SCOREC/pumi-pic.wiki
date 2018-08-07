Particle data structure contains:
     Contains: position, velocity, hitWall, transitTime, wallIndex, perpDistanceToSurface; 

Tracer particles initialized on a grid uniformly (?)

#### 2D Grid dimensions
Grid R: 1 to 2.5

Grid Z: -1.5 to 1.5

<pre>
Data File:

dimensions:
        nTracers = 300000 ;
        nR = 500 ;
        nY = 1 ;
        nZ = 600 ;
variables:
        double Lc(nTracers) ;
        double s(nTracers) ;
        double noIntersection(nTracers) ;
        double gridR(nR) ;
        double gridY(nY) ;
        double gridZ(nZ) ;
data:
# Magnetic connection length values on grid ?
 Lc = 0, 0, .. 5.15776872634888, 5.09258604049683,
      .., 98.4308395385742, 91.6830673217773
--
    12.5954723358154, 12.6072311401367.. 0, 0 ;

 s = -100.002952575684, .. , 4.49425268173218, 4.47728061676025, 
--
    3.45552515983582, .., -100.002952575684 ;

 noIntersection = 1, 1,.., 6.155, 6.253...,-100.00295..,-23.15,
--
    19.9215908050537, 16.8607997894287, .. 1 ;

 gridR = 1, 1.00300598144531, 1.00601208209991, 1.00901806354523, 
--
    2.49098205566406, 2.49398803710938, 2.49699401855469, 2.5 ;

 gridY = 0 ;

 gridZ = -1.5, -1.4949916601181, -1.48998332023621, -1.48497498035431, 
--
    1.49499177932739, 1.5 ;
}
</pre>