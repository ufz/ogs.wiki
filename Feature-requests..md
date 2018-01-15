- 2D simulations in xz, yz, and arbitrary 3D space. https://github.com/ufz/ogs/issues/1746
- VTU input for all BCs (Neumann is done https://github.com/ufz/ogs/pull/1891, Dirichlet is done https://github.com/ufz/ogs/pull/1952)
  - don't drop gml support, preprocessing tools to convert gml->vtu are fine & welcome
  - transient Dirichlet/Neumann BCs from vtus
- Nodal source terms (Direct bcs)!
  - Nodal source terms work (https://github.com/ufz/ogs/pull/1977)
  - Areal options (see issue https://github.com/ufz/ogs/issues/1986)
- Lower order output of p on quadratic nodes
- Staggered scheme for coupled THM proceses (WIP https://github.com/ufz/ogs/pull/1870)
- time stepping based on number of (non-)linear iterations
- Integration point data output (ProtoBuf) (https://github.com/ufz/ogs/issues/1660)
  - Pre/post processing
  - Better idea is to allow e.g. sigma to be set from the prj file as constant/point/cell -data or (stored as struct of arrays in vtu) integration-point data vtk-fields.
- Extend element's normals to quadratic elements (WIP https://github.com/endJunction/ogs/tree/HigherOrderElementNormals)
- Constraints btw DOFs/ periodic BCs /normal dspl. / functions on BCs

- Process dependent boundary conditions (https://github.com/ufz/ogs/issues/1659)
- ProcessCoupling on boundaries

- Phreeqc interface
- ~~Watershed algorithm needed for fast neighbour search~~ Done https://github.com/ufz/ogs/pull/1904
- FD nonlocal local asm tangent stiffness.
- Example InSite Lib output along lines / time
- Mass lumping
- FEM-FCT (http://ta.twi.tudelft.nl/nw/users/matthias/publications/TecRep215.pdf)
- AutoDiff

- Tag `<output>` twice to be given #1865
- petsc, output files #1761
- 2D mesh in x-z domain does not work ##1746
- XML lint on merges to ogs-data #1696
- BHE
- Large deformations
- Fix or delete Crank-Nicolson #1148 @chleh, fixing it unfixable with the current interface. Going to delete it. Ready for PR. (I'd rather keep it (renamed) if the tests are good. endJ)
- DUNE

### From issues

- Definition and structure of curves feature request #1846 opened on Jun 20 by GZiefle 
￼- Output of variables over time at predefined points feature request #1841 opened on Jun 19 by GZiefle 
-￼ Add prj-file option vtk output mode feature request #1839 opened on Jun 16 by bilke 
- Provide tolerances for each vtkdiff comparison feature request #1832 opened on Jun 9 by endJunction 
- OpenMP-parallelized assembly feature request #1163 opened on Apr 25, 2016 by chleh  Blue Sky
- Integration along Geometries feature request #924 opened on Dec 14, 2015 by chleh  Blue Sky

### From #1350
#### Unordered
- [ ] From #1340 by Norihiro: "`MatrixTranslatorGeneral::computeResidual()` calculates residual as `r = M du/dt + K u - b`. This assembly is setting `b`. At the end, the residual becomes `r = inner force - external force` and the sign of the residual is consistent with the Jacobian. I don't think current approach is easy to understand and it should be improved in the future."
- [ ] It would be good to add make internal_pre_doc_qa_page to some of Jenkins' PR jobs in order to test the python and shell scripts? @endJunction. #1362  Linux-PRs maybe, or an extra job just for documentation, s.t. not to pollute the compilations.
- [ ] MaterialID based mesh properties; see [endJunction/ogs/MaterialIdBasedMeshProperties](https://github.com/endJunction/ogs/tree/MaterialIdBasedMeshProperties) branch. with examples!
- [ ] Weak process coupling (depends on Parameters)
- [ ] Fluid property classes for permeability, different models of density and viscosity
- [ ] Heat advection
- [ ] A non-overlapping domain output (parallel vtk)
- [ ] Mathematical expressions (muparser?) For special initial conditions. @chleh: muparser doesn't seem to support callable objects as custom functions, but exprtk does (example 5 on http://www.partow.net/programming/exprtk/).
- [ ] MeshSubsets vs Element::active. Which one to keep, what are the problems being solved with this feature.
- [x] Setup of Rotenburg  model (33e6 cells, steady state groundwater flow) @TomFischer
- [ ] Setup a parallel version of Rotenburg model @TomFischer
- [x] Preparing tools for Hydro II tutorial @TomFischer
- [ ] Enabled compilation under Cygwin and fixed the compilation error under Apple #1324 (the PR has been closed for the time being)
- [ ] ...
#### Backlog:

(4) Essential feature addition / deletion 
- [ ] Data output for each mesh, not for each process (I guess this influences the process interface)
- [ ] Global typedef for integer and real, e.g. `OgsInt`, `OgsReal`. This is necessary for supporting `long long` (e.g. more than 2 billion DoFs (e.g. 20 million HEX27 elements for mechanics in 3D) ) and quad precision, which are also supported by PETSc, Lis, and PARDISO.
- [ ] Introducing Parameters class (I am thinking something like TCLAP but parsing ConfigTree). This enables us to include documentation of parameters into the executable (and force developers to write short documentation for each parameter) so that we can print help of all parameters with `ogs --help-parameters`.

(5) Misc. feature addition / deletion
- [ ] add connectivity info to a DoF table. Currently we need to use both a mesh and a DoF table to get the information.
- [ ] OpenMP for assembly #1163
- [ ] Rework GEOObject, PointVec ... @TomFischer
- [ ] Minimize usage of template techniques for better developer friendly API and shorter compiling time (To be specified. Removing some templates is already given above. ) #1137
- [ ] Customize selection of libraries in cmake #1142
- [ ] rename NumLib/ODESolver to NumLib/TimeIntegration.
- [ ] clean up includes. @endJunction has some fancy tool for it. Maybe by that we already gain some compilation speed (at least if not building from scratch).
- [ ] Pardiso linear solver (see issue #1175)
- [ ] Rename Process to MonolithicProcess
## Documentation
- [ ] Robin type boundary conditions @chleh 
- [ ] Benchmark description for TES and Robin bcs @chleh
- [ ] Write prj file parameter documentation

### DataExplorer

- State of GeoLib::Station feature request #918 opened on Dec 14, 2015 by rinkk  Blue Sky
￼- Sensor Observation Service interface for OGS feature request #917 opened on Dec 14, 2015 by rinkk  Blue Sky
￼- Introduction of JavaScript-based visualisation for time series data and histograms feature request #916 opened on Dec 14, 2015 by rinkk  Blue Sky
- Reinstating DataExplorer features for BC/ST/IC feature request #915 opened on Dec 14, 2015 by rinkk  Update DataExplorer to current input files
- See / Edit Legend in OGSExplorer feature request gui #295 opened on Jan 21, 2014 by waltherm  Blue Sky
- Edit geometric objects feature request gui #272 opened on Nov 25, 2013 by waltherm  Blue Sky
- Selecting Objects in 3D Render View feature request gui #271 opened on Nov 25, 2013 by waltherm  Blue Sky
- Sort after attributes in OGS_DataExplorer feature request gui #270 opened on Nov 25, 2013 by waltherm  Blue Sky
- GUI: Element selection based on VTK-Filters feature request gui #59 opened on Nov 27, 2012 by rinkk  Blue Sky
- Store and load "state" of DataExplorer visualization. https://github.com/ufz/ogs/issues/1653