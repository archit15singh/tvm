# PyTorch Tensor.unfold on LLVM

The candidate changes two Python files. Both detached Python checkouts use the same native libraries built at the base commit. The regression file is applied to the base before the comparison. The setup verifies which checkout supplies the Python module and checks for LLVM.

To replay, install versions.txt with Python 3.13 and initialize the pinned 3rdparty/tvm-tirx submodule in the base checkout. Configure and build from there.

```sh
cmake -S . -B build -G Ninja -DTVM_USE_INSTALLED_TIRX=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS_RELEASE="-O0 -DNDEBUG" -DPython_EXECUTABLE="$(command -v python)"
cmake --build build --parallel 6
export TVM_NATIVE_LIBS="$PWD/build/lib"
```

Run the command arrays from plan.json in each source tree. To repeat the full file comparison, use each revision's own tests and remove the suite's -k filter. See full-suite.txt for the separate unfiltered results.
