The following is a typical use of GPU in current GITR. The function called, geometry_check is coded just as a normal C++ without any major change in structure specifically for data parallel use. The atomic operation is used for thread safety. The main difference is the way it is called using thrust. There was a brief discussion on the GITR call. They are trying to use kokkos in Xolotl, but it seems it is not as easy as using thrust.

geometry_check geometry_check0(particleArray, ....);

```C++
//Time step loop
for(tt; tt< nTimesteps; tt++)
{
    thrust::for_each(thrust::device, particleBegin+pStartIndx[world_rank],      
    particleBegin+pStartIndx[world_rank]+nActiveParticlesOnRank[world_rank], geometry_check0);

…
}

class geometry_check
{
// constructor, sets some variables

__device__  
void operator()(std::size_t indx) const 
{ 
	//normal coding, except using atomicAdd if CUDA available.

	if(hit==0.0)
   	{
   		Copy variables from passed pointer to local variables etc.
        		Calculate SQRT, etc.
        		if(periodic)
        		{
             		       Calculate atan2f, SQRT, angle etc. 
             		        if(angle < boundary_angle)
            			{
                 			Calculate x, v etc using sin, cos..
          			}
         			else ...
       		        }//if

       		for( ) //hashes
       		{
			if() select the hash
                }
        }
    	if(surface)
   	{
              	if()
              	{
			#if USE_CUDA > 0
                  		atomicAdd(&surfaces->energy[ind], particlesPointer->weight[indx]);
				atomicAdd(...);
			#else ...
		}
	}
}
}; //class
```