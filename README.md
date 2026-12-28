# Repeated tuple reads in Relax

The replay applies only the regression test file to the base. The candidate includes both the compiler change and tests. Each builds in a detached checkout.

To reproduce, install the versions in `versions.txt` with Python 3.13, initialize the pinned `3rdparty/tvm-tirx` submodule in a source checkout and set `TIRX_SOURCE` to its absolute path. From a clean checkout of each revision, run the command arrays in `plan.json` with the same virtual environment active. Use the candidate's test file on the base. The setup extracts the pinned compiler-rt headers for the installed TIRx build. Set `TVM_DIAGNOSTICS` to an existing writable directory to collect the four separate platform probes and exit statuses. The regression command filters repeated target warnings and local paths while preserving the test exit code. The setup logs show the LLVM target warnings on this host.

The suite had 134 passes and one expected failure. Three CUDA tests and one test using GNU linker flags failed separately on both revisions on macOS. Raw host-specific diagnostics are excluded.

### Local verification

Base `cfe3d98b48ac710d593b4dc2198a4a6fb9ce69da` · Candidate `2299b5cb4479dedd69290c5cc89444214b58d7c5` · macOS-27.0.1-arm64-arm-64bit-Mach-O

| Check | Base | Candidate |
| --- | --- | --- |
| Repeated tuple read on LLVM VM | expected Tensor | 1 passed |
| Build TVM against apache-tvm-tirx 0.1.0 | Passed | Passed |
| Basic storage and tensor release | Passed | Passed |
| Reapply after default pipeline | Passed | Passed |
| Five Relax files excluding three CUDA cases and GNU linker test | — | Passed |

Coverage limits
- Failure scenarios omitted — No new invalid-input path. The regression exercises a valid program that failed at runtime.
