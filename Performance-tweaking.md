The default builds are set in such a way that any mistakes are found as early as possible. This includes:

 - The default build type is Debug
 - Eigen matrices are initialized with NaN
 - ...

Usually this safety features take some cycles to run resulting in slower than possible execution. To improve this there are several options:
 - Build in release mode: CMAKE_BUILD_TYPE=Release
 - Choose native cpu architecture (this is default): OGS_CPU_ARCHITECTURE=native
 - Use fixed size matrices: OGS_EIGEN_DYNAMIC_SHAPE_MATRICES=OFF
 - Don't initialize matrices by default: OGS_EIGEN_INITIALIZE_MATRICES_BY_NAN=OFF
 - Potentially reduce log level choosing between OGS_LOG_LEVEL=LOGOG_LEVEL_DEBUG (most verbose), LOGOG_LEVEL_INFO, LOGOG_LEVEL_WARN, LOGOG_LEVEL_ERROR, LOGOG_LEVEL_NONE (no output at all)