### Force evaluation
In DCS, GITR doesn't compile with this option.
If it is not done, does it affect simulation ? Is it only for debugging and plotting ?

Sets properties of first nR_force x nZ_force particles here https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L3453. Ion temperature is set as E field by this https://github.com/ORNL-Fusion/GITR/blob/master/include/Particles.h#L97. So, particle velocities of these first few (many) particles are 
changed before initializing Boris move, and all physics. At the end of force evaluation and initialization of physics functions, particle properties are reset to be that from file.