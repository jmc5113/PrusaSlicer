# Building PrusaSlicer on Windows


## 0. Prerequisites

The following tools need to be installed on your computer:
- Microsoft Visual Studio (2019, 2022, or later) with the **C++ Desktop Development** workload
- CMake (bundled with Visual Studio, or install separately)
- git

**Important:** You must use the **x64 Native Tools Command Prompt** from a Visual Studio installation that includes CMake. The "BuildTools" SKU may not include CMake in its PATH. Verify by running `cmake --version` — if it's not found, use a different VS prompt or add CMake to your PATH manually.


## 1. Download sources

Clone the repository. Use a directory relatively close to the drive root, so the path is not too long. Avoid spaces and non-ASCII characters. To place it in `C:\src\PrusaSlicer`, run:
```
c:> mkdir src
c:> cd src
c:\src> git clone https://github.com/prusa3d/PrusaSlicer.git
```


## 2. Manual Build Instructions

### Step 1: Compile the dependencies

Dependencies are updated seldomly, thus they are compiled out of the PrusaSlicer source tree.
Open the **x64 Native Tools Command Prompt** and run the following:
```
cd c:\src\PrusaSlicer\deps
mkdir build
cd build
cmake .. -DDEP_DEBUG=OFF -DDEP_CMAKE_OPTS=-DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build . --config Release
```

**Notes:**
- `-DDEP_DEBUG=OFF` builds only Release variants (faster build, ~45 min instead of ~90 min).
- `-DDEP_CMAKE_OPTS=-DCMAKE_POLICY_VERSION_MINIMUM=3.5` is required for **CMake 4.0+** which removed compatibility with `cmake_minimum_required` < 3.5 used by some upstream dependencies (Blosc, Boost, etc.). If you're using CMake 3.x, this flag is harmless but unnecessary.
- Expect this to take 30-60 minutes depending on your hardware.
- You only need to build deps once (or when dependencies change upstream).

### Step 2: Generate Visual Studio project file for PrusaSlicer

From the same **x64 Native Tools Command Prompt**:
```
cd c:\src\PrusaSlicer
mkdir build
cd build
cmake .. -DCMAKE_PREFIX_PATH="c:\src\PrusaSlicer\deps\build\destdir\usr\local" ^
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ^
  -DOPENVDB_FIND_MODULE_PATH="c:\src\PrusaSlicer\deps\build\destdir\usr\local\lib\cmake\OpenVDB" ^
  -DCMAKE_SHARED_LINKER_FLAGS="c:\src\PrusaSlicer\deps\build\destdir\usr\local\lib\libblosc.lib"
```

**Notes:**
- `CMAKE_PREFIX_PATH` must be an absolute path. A relative path will not work.
- `OPENVDB_FIND_MODULE_PATH` tells CMake where to find the OpenVDB find module from the deps build.
- `CMAKE_SHARED_LINKER_FLAGS` with `libblosc.lib` resolves Blosc symbols that OpenVDB depends on but doesn't transitively link.

### Step 3: Build PrusaSlicer

From the command line:
```
cmake --build . --config Release
```

Or open `c:\src\PrusaSlicer\build\PrusaSlicer.sln` in Visual Studio, select `PrusaSlicer_app_gui` as your startup project (right-click → Set as Startup Project), then Build → Rebuild Solution.

### Step 4: Copy runtime DLLs

Copy the required shared libraries into the build output directory:
```
copy "c:\src\PrusaSlicer\deps\build\destdir\usr\local\bin\libgmp-10.dll" "c:\src\PrusaSlicer\build\src\Release\"
copy "c:\src\PrusaSlicer\deps\build\destdir\usr\local\bin\libmpfr-4.dll" "c:\src\PrusaSlicer\build\src\Release\"
```

### Step 5: Run

The built executables are at:
- `c:\src\PrusaSlicer\build\src\Release\prusa-slicer.exe` (GUI)
- `c:\src\PrusaSlicer\build\src\Release\prusa-slicer-console.exe` (CLI)

PrusaSlicer should start. You're up and running!

### Incremental Rebuilds

After making code changes, you only need to run from the **x64 Native Tools Command Prompt**:
```
cd c:\src\PrusaSlicer\build
cmake --build . --config Release
```
CMake will only recompile changed files. No need to re-run `cmake ..` unless you modify CMakeLists.txt or add/remove source files.

### Running Unit Tests

For the most complete unit testing, use the Debug build option `-DCMAKE_BUILD_TYPE=Debug` when running cmake.
Without the Debug build, internal assert statements are not tested.

To run the unit tests:
```
cd build
ctest -C Release
```

The unit tests can be found by:
```
dir build\tests\*\*_tests.exe
```

Any of these unit tests can be run directly, e.g.:
```
.\tests\fff_print\Release\fff_print_tests.exe
```


## 3. Troubleshooting

### CMake 4.x: "Compatibility with CMake < 3.5 has been removed"
Several upstream dependencies (Blosc, Boost/predef, Eigen, etc.) use old `cmake_minimum_required` values. Pass `-DDEP_CMAKE_OPTS=-DCMAKE_POLICY_VERSION_MINIMUM=3.5` when configuring deps to work around this.

### "OpenVDB could not be found with the bundled find module"
Pass `-DOPENVDB_FIND_MODULE_PATH="<deps>/destdir/usr/local/lib/cmake/OpenVDB"` to the app cmake configure step.

### Unresolved externals: `blosc_compress_ctx`, `blosc_decompress_ctx`, etc.
OpenVDB depends on Blosc but doesn't transitively link it. Add `-DCMAKE_SHARED_LINKER_FLAGS="<deps>/destdir/usr/local/lib/libblosc.lib"` to the app cmake configure step.

### "PrusaSlicer.dll was not loaded" at runtime
Copy `libgmp-10.dll` and `libmpfr-4.dll` from `deps\build\destdir\usr\local\bin\` into the same directory as `prusa-slicer.exe`.

### "'cmake' is not recognized as an internal or external command"
You're using a Developer Command Prompt that doesn't include CMake in its PATH. Use the **x64 Native Tools Command Prompt** from a full Visual Studio installation (not BuildTools), or add CMake to your PATH:
```
set PATH=%PATH%;C:\Program Files\CMake\bin
```

