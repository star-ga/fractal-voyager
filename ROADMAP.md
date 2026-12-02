# Roadmap

The explorer's WGSL and GLSL shaders are today written by hand and checked against
the MIND kernel by known-answer tests. The roadmap makes the MIND kernel their
source.

1. **Shaders generated from `src/main.mind`.** The WGSL and GLSL ES 3.00 fragment
   shaders embedded in `web/index.html` are emitted by the MIND toolchain from the
   kernel, checked in with the generating command and the generator's hash.
   `scripts/extract-shaders.mjs` becomes the drift check: CI regenerates the
   shaders and fails if the embedded text differs. The known-answer checks keep
   running against the same kernel. Done when CI regenerates, `naga` and
   `glslangValidator` accept the output, the page renders from the generated
   shaders, and the README's provenance sentence is rewritten from the CI run.
   Status: blocked on a WGSL/GLSL emission target in the compiler.
2. **Port the remaining shader paths to the kernel.** Smooth iteration count and
   the Neon, Psychedelic, Plasma and Galaxy palettes need `log`/`sin`; port them
   once f64 crosses a module boundary in the compiler, so item 1 covers the whole
   shader, not a subset.
3. **Native build of the reference.** Replace the MLIR + clang shim in
   `scripts/run-checks.sh` with the compiler's native backend once f64 is admitted
   there; same known-answer checks.

## Native build of the reference under the float policy (2026-12-01)

Status: Proposed; implementation and validation pending.

Based on recent research. This entry sets the acceptance of item 3 above. It
waits for one entry of the compiler roadmap. The entry has the title "Float
fusion policy and bit-equal function versions (2026-12-01)". It stands in the
section "Deterministic numbers, parallel loops, trap records and library base
(2026-12-01)". The entry also waits for f64 in the native back end. Items 1 and
2 do not change. The shaders stay hand-written. This entry plans no shader
emission.

Owned work: the native build of `src/main.mind` follows the float policy of the
compiler. The compiler emits no fused multiply-add unless the program calls the
named fused operation. Some terms are a product that the code adds to another
term or takes from it. They stand in the orbit update of the four escape loops,
the view mapping and the colour packing. Each such product stays an unfused
multiply followed by an add. The native image passes the image check that finds
no fused instruction. The check has one positive control. It reports a scratch
copy of the kernel that calls the named fused operation. The kernel prints the
known-answer values of its checks as one result stream, in addition to the
failed-check count. The MLIR path, the native path and the interpreter give one
SHA-256 of this stream. Each cast between f64 and i64 uses the conversion cells
of the number table of the compiler. The kernel inputs stay in the range of
those cells, and the range is part of the checks. The MLIR shim of
`scripts/run-checks.sh` stays as the reference until the native path gives equal
bytes for one release.

Acceptance: the image check finds no fused instruction in the native image, and
it finds the planted one. The result stream has one SHA-256 on the MLIR path,
the native path and the interpreter. The interpreter leg needs the CPU runtime
that the public release does not include. That leg stays unverified until the
runtime is available. A planted change of one expected value turns the checks
red. The failed-check count is 0. The hash claim covers the reference kernel
only. The kernel has a run record on CPU only. GPU, TPU and NPU have no run
record for it and stay unverified. The WebGPU and WebGL2 shaders compute in f32
and are outside this claim.
