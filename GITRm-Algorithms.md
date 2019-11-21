## Adjacency Search

![Figure](https://github.com/SCOREC/pumipic-data/blob/master/search_edgecase.png)

Particle path is red line and end point is red sphere. When the triangle 1 is checked for intersection, it won’t find any since particle path coincides with the bottom edge.

Commonly used method is to increase the tolerance to stretch the edge so that the intersection will be detected on edge between triangles 1 and 2. But that will be a problem since the next adjacent element 2 won’t find particle path to intersect with any of its edges, unless its lower vertex is moved downward by the amount of the increased tolerance. Moving vertex would be complicated.

Another method is to perturb the particles’ initial position towards the triangle 1. This is in place, but not tested yet. But there is no difference between this approach and the one that increases tolerance. This is obvious from the fact that the perturbed particle’s path (blue dotted line) will find intersection with an edge between triangle 1 and 2, leading to search in triangle 2.

It seems the only way is to have barycentric coordinate based old method of search when the line-triangle intersection fails.

***

## Particle Push in GITR

In short, **all fields are used from previous position, and velocity from current position.**

GITR uses Boris method. It also has RK4 (Runge-Kutta) but not used. 

GITR will need 3 position and 3 Efields, 3 Pre-sheath fields, 3 sheath fields, and 3 B fields from previous position. Only velocity is used from current position. The electric fields can be combined, resulting in **3-position, 3-Efield , 3-BField from previous position**, and  3-velocity from current position. This is by assuming that fields are saved after interpolation from vertices to the particle position, which can be done in the adjacency search routine once the particle’s containing element is found. 

Copying the fields and storing in particles’ data structure will work. This is how it is done in XGCm. Since particle push should not need more than a few surrounding elements, accessing previous element is also possible. 

### Boris Method
Spatial motion is calculated a 1/2 step off from momentum/energy evolution. Fields are only evaluated once where momentum kick is applied. Works by shifting the position and velocity of the particle by Delta_t/2 to make the scheme time-centered. The procedure of advancing velocity is done in 3 steps: 
a half-acceleration by the electric field, a rotation of the velocity vector by the magnetic field, and another half-acceleration by the electric field.

    E = combined (sheathE + pre_sheathE + background Efield from ?)
    E,B, prev_position from previous position; velocity=current.
    q = charge*1.60217662e-19/amu*1.6737236e-27 * dt * 0.5
    coeff = 2.0f * q/(1.0+(q*Bmag)^2)
    v_minus = velocity + q*E
    v_prime = v_minus + q*(v_minus x B)
    vel = v_minus + coeff*(v_prime x B)
    velocity = vel + q*E
    position = prev_position + velocity * dt

### RK4 Method

     velocity = current_velocity;  
     dt = time_step/4
     E, B = from previous; E is combined
     q = charge*1.60217662e-19/amu*1.6737236e-27 * dt * 0.5
     k1r = dt * velocity
     k1v = dt * q * (E + (velocity x B))
     r2 = prev_pos + 0.5*k1r
     v2 = velocity + 0.5*k1v
     Repeat the above 3 more times.
     new_position = prev_pos + 1/6 * (k1r + 2*k2r + 2*k3r + k4r)
     new_velocity = velocity + 1/6 * (k1v + 2*k2v + 2*k3v + k4v)

Boris push is only second order accurate, and error increases rapidly within each cycle (gyro motion in our case ?). But the errors don’t accumulate. RK4  is approx fifth order accurate. But 4 times more field calculations per step, and errors slowly accumulate.

## Particle Push in XGCm

In XGC, particle push happens in two RK2 (outer) steps. In the first RK2 step, the particle data and fields are stored, and the current step values are used. In the 2nd RK2 step the previous stored values are used. In each of the steps, RK4 sub-steps are used, making use of previous step's data, and thus are similar to the whole push process in GITR. 

In XGCm the outer RK2 steps are done together (in buffer if on the edge) in a rank, therefore no need of migration. In XGC1 the RK2 outer steps are done independent of which rank it is in: the 1st step values are accessed by MPI (if needed) while doing the 2nd step. 

XGCm push is effectively independent of previous particle position (in the sense that each complete push lands on a position, since the needed data is created in itself. But GITR push is chained between any two adjacent positions.

Particle data in XGCm are in C++. Calculation of push is done in Fortran, using data accessed from C++. 
There is no effect of unstructured mesh in accessing and copying data from C++ which are stored contiguously as vectors, making it structure of arrays. 

  
       loop over 2 RK2 sub-steps
          if  sub_step=1:
               store ptcl data
               use stored data to calculate quantities using RK4 method
          if sub_step=2
               use stored data and values from previous calculation using RK4 method, to push