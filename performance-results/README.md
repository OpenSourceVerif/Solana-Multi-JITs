# SBPF JIT benchmarks on RISC-V and x86-64

## Configuration

- **Benchmark** — [vm_execution.rs](../benches/vm_execution.rs) in this checkout runs 32 JIT cases across SBPF V0, V3 and V4.
- **JIT** — The benchmark disables random NOP insertion on both targets with `noop_instruction_rate = 0`. This removes one source of randomness in the generated code to reduce timing variability across runs.
- **Host** — Intel Core Ultra 7 255H, x86-64 Linux on WSL2, logical CPU 4.
- **Emulation** — QEMU 8.2.7 user mode. Each of two rounds ran all 32 RISC-V cases first, then all 32 x86-64 cases in a separate process.
- **Build** — Rust and Cargo 1.96.0, GCC 11.4.0, glibc 2.35, optimized `bench` profile with the default `jit` feature.
- **Criterion 0.8.2** — 3 s warm-up, 5 s measurement target, 100 samples and 10,000 bootstrap resamples per case. Criterion can extend sampling to collect all 100 samples.

Each timed iteration restores the registers and instruction budget, runs the compiled program and checks the instruction count and return value. Compilation and interpreter checks occur before timing.

## Run the benchmarks

Run in Bash from the repository root with both Rust targets, GNU linkers, Linux sysroots and cached Cargo dependencies installed. Set `QEMU_DIR` if the QEMU binaries are installed elsewhere.

```bash
set -euo pipefail
qemu=${QEMU_DIR:-/nix/store/5bcjz367k0a1w11xiynawrqp7bf2qxrj-qemu-8.2.7/bin}
out=$(mktemp -d)
rv=riscv64gc-unknown-linux-gnu
x64=x86_64-unknown-linux-gnu
xroot="$out/x86-sysroot"
mkdir -p "$xroot"/{lib64,lib/x86_64-linux-gnu}
ln -s /lib64/ld-linux-x86-64.so.2 "$xroot/lib64/"
ln -s /lib/x86_64-linux-gnu/{libc.so.6,libm.so.6,libgcc_s.so.1,libpthread.so.0,ld-linux-x86-64.so.2} "$xroot/lib/x86_64-linux-gnu/"

export CARGO_TARGET_RISCV64GC_UNKNOWN_LINUX_GNU_LINKER=riscv64-linux-gnu-gcc
export CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=x86_64-linux-gnu-gcc
export LC_ALL=C CARGO_TERM_COLOR=never CARGO_TARGET_DIR="$out/target"
for target in "$rv" "$x64"; do
    cargo +stable bench --offline --locked --target "$target" --bench vm_execution --no-run
done

opts=(--noplot --sample-size 100 --warm-up-time 3 --measurement-time 5 --nresamples 10000 --bench)
run_jit() {
    local name=$1 target=$2 runner=$3 sysroot=$4 exe
    exe=$(find "$out/target/$target/release/deps" -type f -executable -name 'vm_execution-*')
    CRITERION_HOME="$out/criterion/$name" taskset -c 4 "$qemu/$runner" -L "$sysroot" \
        "$exe" "${opts[@]}" > "$out/$name.txt" 2>&1
}
for suffix in '' '-v2'; do
    run_jit "riscv-qemu-bench$suffix" "$rv" qemu-riscv64 /usr/riscv64-linux-gnu
    run_jit "x86-qemu-bench$suffix" "$x64" qemu-x86_64 "$xroot"
done
echo "Results saved in $out"
```

## Results

The ratio is `T(qemu-riscv) / T(qemu-x64)`. Values below 1 indicate a shorter RISC-V execution time under QEMU. Counts use the unrounded Criterion estimates for all 32 cases in each round.

| Run | RISC-V log | x86-64 log | RISC-V shorter / longer | Ratio range |
| --- | --- | --- | ---: | ---: |
| 1 | [riscv-qemu-bench.txt](riscv-qemu-bench.txt) | [x86-qemu-bench.txt](x86-qemu-bench.txt) | 32 / 0 | 0.2228–0.9388 |
| 2 | [riscv-qemu-bench-v2.txt](riscv-qemu-bench-v2.txt) | [x86-qemu-bench-v2.txt](x86-qemu-bench-v2.txt) | 32 / 0 | 0.2173–0.9817 |

[compare-results.xlsx](compare-results.xlsx) includes three sheets. Its file properties record the NOP setting, timestamps and SHA-256 hashes of the benchmark source, binaries and logs.

- **Run 1** and **Run 2** show execution times in µs and their ratios. The `lowest` and `highest` columns give the bounds of the 95% confidence intervals for each time estimate.
- **Samples** lists all 12,800 samples with iteration counts and elapsed times.
