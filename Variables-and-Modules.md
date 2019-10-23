# How to assign Variables to Modules

A software project like GRASP, contains a set of variables that are assigned to modules and shared through the USE construct. For readability it is desirable to develop the software with a consistent set of variables, that is, the same name for the same concept throughout the project.  Right now we have NW and NWF -- I think we decided on NW. 

There are different types of variables -- local to a routine and global where the latter are shared through the data portion of a module.  Variables can also be shared as arguments of a procedure but generally these should be restricted to those that represent options for a code.  For example, a quadrature function can have an input argument to represents the different integrands.  Since local variables are only in the scope of one procedure, they are independent and are not a concern.

Let us consider global variables as a spread sheet of variable names (rows) versus routines (columns) in which they are used.  For every array variable the following is important.  
 
  1. the routine that allocates the array
  2. the routines that use the array
  3. the routine that deallocates the array

Generally it is advisable to allocate and deallocate arrays in the same module. When the array is part of a particular object, it is declared in the object's module and then USEd in all other modules.  

The allocation of arrays involves variables that define the size of the case (calculation) under consideration. These may be fixed values, integer variables of PARAMETER type, that are known at compile time.  But they also may be variables that are deduced or reported as data from some earlier stage of the calculation.  An example is NW, the number of orbitals in the current case, whereas NWX (a parameter) is the largest value supported by the current code, namely NWX=127.  

In order to determine the parameters, variables, and arrays needed for OOGRASP, we should develop independent programs that explicitly define all needed arrays (no USE) so that we can start a list of variables or arrays, the routines that are used, and assign them to modules. I will go back and review the load.f90 from the point of view. 


