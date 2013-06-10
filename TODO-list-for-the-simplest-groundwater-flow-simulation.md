Tasks to be done for being able to simulate the simplest groundwaterflow (let's say non-parallel, 2d, steady-state)

| Task  | Who  | When |  Status | 
|:-----------|:-----------|:-----------|:------------:|
| ~~merge BaseLib from norihiro's branch~~  | LB et al  | - Dec 2012 | completed | 
| ~~add SystemOfLinearEquations in MathLib~~   | NW, WW, TF, DN | - Dec 2012 | completed | 
| decide a library for local matrix and vector   | HS, DN et al  | Dec 2012 - | in progress |  
| -> reorganize MathLib/LinAlg | NW, WW, TF, DN | Jan- 2013  | in progress |  
| * reorganize Matrix |  | | |  
| * reorganize Vector |  | | |  
| * remove SystemOfLinearEquations and add LinearSolver classes |  | | |  
| -> add DiscreteLib (interface, serial) | NW, WW, TF, DN | Jan- 2013  | in progress |  
| --> add DiscreteLib (MPI, PETSc) | WW | July (?) - 2013  |  |  
| -> add FemLib (2d triangle, gauss integration) | NW, WW et al  | Feb- 2013 | in progress |
| design general physics libraries such as material modeling  | HS, TK | Jan- 2013 | in progress |
| -> material modeling for Richards flow  | HS, TK | Jan- 2013 | in progress |
| -> decide input file formats  | ? |  |   |
| --> integrate the physics libraries and the numerical libraries  | ?  |  |   |
| ---> implement a simulation module for groundwater flow  | ?  |  |   |

