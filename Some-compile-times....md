# Used script

```{sh}
#!/bin/sh

set -e

export MAKEFLAGS="-j3"

(
    cd ../src
    if [ "`git status --porcelain | wc -l`" -ne 0 ]; then
        echo "Source directory contains untracked/uncommitted changes. Aborting" >&2
        exit 1
    fi
) || exit 1


if ! mkdir "build" &>/dev/null; then
    echo "WARNING: reusing existing build directory!" >&2
    read -r -p "Hit enter to continue "
fi

cd build

# set some cmake option I usually use
if ! cmake ../../src \
    -DCMAKE_BUILD_TYPE=Release \
    -DOGS_EIGEN_DYNAMIC_SHAPE_MATRICES=ON \
    -DOGS_USE_LIS=ON;
then
    # workaround for second git worktree
    (
        cd CMakeFiles/git-data
        ln -s HEAD head-ref
    )
    cmake .
fi

# initial build in fresh build directory
time make ogs

# make a non-trivial change to the code
echo "inline void unused_dummy_function() {}" >> ../../src/ProcessLib/TES/TESLocalAssemblerInner.h

# supposedly faster second build
time make ogs
```