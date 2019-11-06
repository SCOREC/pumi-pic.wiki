### GITRm Usage of OMEGA_H and particle_structures (SCS)

  Keep device data in class, which is the best way to store states. Whereas no-class header file
  /anonymous-namespace are good for state-less stuff such as a group of functions, or constants.
  In Omega_h the object copy is done by re-using the underlying device data, making the copy low overhead,
  unlike host objects copying all data or messing around with pointers. 
  On GPU, private functions have problem to run, so all such functions have to be public.
  Private functions may still be used in the code to do local processing.
  
  Current kernels are done as inline functions in hpp files. This is to help inlining as far as
  possible from the programmer's side. It is straightforward to move those to cpp, in case this is not needed.
  The keyward 'inline' is also required if definition and declaration are not separated in files, when
  there is no class or namespace.
   
  When single-step initialization processes are done, the methods used may differ from those done
  in the iterative loop. For example, the extra time to convert o::Write<> to o::Reals is not worth
  in the single-step process. Whereas it is required in the main-loop, when the data is prepared
  before starting the main loop. But in the main loop, if the data is prepared on the fly, then 
  converting o::Write<> to o::Reals may or may not be useful, depending on how many times the 
  same data is used. Profiling is needed to decide this level of optimization.
  If only one or a few times the data is used, then converting o::Write<> to o::Reals may not be
  efficient compared to using o::Write<>. This is the case especially in summit.  (TODO verify this)

  
  Most of the functions should be used in device only. Due to this reason, most of the code using 
  those functions should be run on GPU. Don't use [] in host on device data such as 
  o::Write and o::Read, since [] will be a device operator for device data. Whereas for
   HostWrite, HostRead, the [] can be used on host.
   
  File read/write is done on host. File read/write uses o::HostWrite, which is simialr to  
  C-style dynamic-array taking run-time size for creation, but easier when conversion to/from 
  device data is done. 
  
  OMEGA_H_LAMBDA or SCS_LAMBDA can be used for accessing device data. 
  If particle data (SCS) is to be used, then SCS_LAMBDA is the correct way.
  Note that the 'pid' is not particle sequential index or id, which is stored specifically in SCS.
  When storing particle specific stuff for intermediate use, there are 2 ways: 1) use scs-capacity
  as array size, or 2) use total number of particles as array size. If option (1) is used ,
  then the array filled is valid only in the current iteration, specifically until SCS is re-built.
  If option (2) is used, the the index should be permanent particle id retrieved from the 
  SCS data member. The option (1) has disadvantage that the array-size should be too large to
  accommodate the 'pid', which potentially has not limit. Or, the array would have to be generated
  in each iteration, which seems to be not efficient in summit.
  The option (2) has disadvantage that the array is fixed size, causing 
  carrying around many unused elements towards the end of simulation.
  
  OMEGA_H_LAMBDA is the right way to process device data when particle data is not used.
  When both particle and array device data are used, SCS_LAMBDA is to be used.
           
  ### Usage

  ```
  //in class hpp file
  o::Reals data;
  
  // in cpp file 
  data = o::Reals(o::HostWrite<o::Real>dataIn);
 
 OMEGA_H_DEVICE void subFunc(o::Reals& data) {
   //to print first element
    printf("%g ", data[i]); //OK
  }
 
  //somewhere in the class definition
  inline void func(o::Reals& data) {
    //to print first element
    printf("%g ", data[i]); //Error
    
    //Use
    o::parallel_for(1, OMEGA_H_LAMBDA(const int& i){
      printf("%g ", data[i]);
    });

    auto lambda = OMEGA_H_LAMBDA(const int& i){
      subFunc(data);
    }
    o::parallel_for(n, lambda);
  }
  
  int main() {
    ...create object, obj
    func(obj.data); //OK, calling kernel
    subFunc(obj.data); //ERROR, not a kernel
  }
 ```
 
### Debugging

 Useful method of using core dump for investigating memory error:
 https://jvns.ca/blog/2018/04/28/debugging-a-segfault-on-linux/
 
 #### Memory error not always visible

```
  OMEGA_H_DEVICE myFunction(Omega_h::Write<Omega_h::Real> &data) {
    //do something, uninitialized memory error is swallowed
  }
  
  void kernel(Omega_h::Write<Omega_h::Real> &data) {
  auto lambda = SCS_LAMBDA(const int &elem, const int &pid, const int &mask) {
    // pass unitialized data
    myFunction(data);
  };
  scs->parallel_for(lambda);
        
  }
 ```
 The solution is to use assert or OMEGA_H_CHECK() before accessing arrays.
 
   
### Mesh

```
    see description: Omega_h_simplex.hpp, Omega_h_refine_topology.hpp line 26
   face_vert:0,2,1; 0,1,3; 1,2,3; 2,0,3.
   corresp. opp. vertexes: 3,2,0,1, by simplex_opposite_template(3, 2, iface, i) ?
   Side note: r3d.cpp line 528: 3,2,1; 0,2,3; 0,3,1; 0,1,2 .Vertexes opp.:0,1,2,3
              3
            / | \
          /   |   \
         0----|----2
          \   |   /
            \ | /
              1
```  
see https://github.com/SCOREC/pumi-pic/wiki/Omega_h-Simplex
  
      
 
 
  