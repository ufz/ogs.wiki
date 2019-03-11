### Features:

#### New processes:
* HeatTransportBHE Process, [#2271](https://github.com/ufz/ogs/pull/2271), [#2275](https://github.com/ufz/ogs/pull/2275)

#### Other process' changes:

#### Material model changes:

#### Testing and documentation:

- Commits containing `[ci skip]` in the commit message do not trigger a Jenkins build
- Migrated Appveyor tests to Azure Pipelines, #2342
- Re-enabled code coverage reports (for the testrunner only) with Codecov, #2333, #2336
- Jenkins shows nice summaries of compiler warnings, #2206
- Added cppcheck, clang-tidy and include-what-you-use, #2078, #2328, #2377
- Large tests are run on Jenkins upon master merge, #2056
- Added check for header standalone compilation, can be enabled with 'OGS_CHECK_HEADER_COMPILATION=ON', #2043

#### New tools & CLI usage:

- `ogs --help` shows the given CMake options, #2210

### Infrastructure:

- Migrated LFS storage from GitLab to Artifactory, #2359
- Optimized ctest runtime by starting long-running benchmarks first, #2310
- Proper RPATH handling for shared library installations, #2208
- Package OGS inside container with Singularity, #2193, #2356
- Migrated opengeosys.org to a static site generator unifying documentation and general OGS info, #2088, #2095, #2123
- Speed-up CMake run time, #2072, #2392

#### CMake options changes:

- `OGS_USE_PYTHON` enables Python BCs, #2170
- `OGS_BUILD_TESTS` was renamed to `BUILD_TESTING`, #2350
- Added `OGS_USE_CVODE`, #2344
- Added `OGS_BUILD_PROCESSES` for `;`-separated list of processes to build, #2233
- `OGS_USE_CONAN=ON` is now the default when `conan` was found, #2207

#### Other

- Python tested version 3.7.2
- CMake minimum version 3.10
- Boost minimum version 1.66.0
- Qt tested version 5.11.2
- Removed writing of xsd header in XML files, #2198
- VTK minimum version 8.1, #2158
- Visual Studio minimum version 2017, 