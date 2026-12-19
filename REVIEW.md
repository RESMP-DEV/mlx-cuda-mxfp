<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/mlx-cuda-mxfp

## What matters

- `bootstrap_cuda.sh` owns CUDA header discovery and writes `.mlx-cuda-env` with `CUDA_HOME`, `CUDA_PATH`, and `LD_LIBRARY_PATH`.
- The probe emits one JSON record per format and exercises the live driver; device names and timings are observations, not inferred capability claims.
- The repository stays separate from model weights and quantization code and contains no credentials, provider configuration, model paths, or benchmark answers.

## Blocking

- A change that commits credentials, provider configuration, model paths, or benchmark answers.
- A change that hardcodes `/usr/local/cuda` in `bootstrap_cuda.sh` instead of discovering the pinned package's headers.
- A change that reports a device capability without a live driver observation.

## Accepted

- `VENV`, `PYTHON_VERSION`, and `UV_BIN` may be overridden when set consistently for both scripts.
- A runtime-only cloud image can load MLX and report a GPU yet fail at the first MXFP operation without CUDA headers; `bootstrap_cuda.sh` exists for that case.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `./bootstrap_cuda.sh` passes on the change.
- `./run_probe.sh --m 256 --n 4096 --k 4096 --iterations 100` passes on the change and emits one JSON record per format.
- The repository names no unit-test command; the PR body records the exact command run and its exit code.
