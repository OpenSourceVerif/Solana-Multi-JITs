# Parrot JIT benchmarks on RISC-V and x86-64

## Configuration

- **Benchmark** — [vm_execution.rs](../benches/vm_execution.rs), commit `235111a`, 32 `parrot_jit` cases (SBPF V0, V3 and V4).
- **Host** — Intel Core Ultra 7 255H, x86-64 Linux on WSL2, logical CPU 4.
- **Emulation** — QEMU 8.2.7 user mode, one process per target, RISC-V first.
- **Build** — Rust and Cargo 1.96.0, GCC 11.4.0, glibc 2.35, optimized `bench` profile.
- **Criterion 0.8.2** — 3 s warm-up, 5 s measurement target, 100 samples and 10,000 bootstrap resamples per case.

## Run the benchmarks

Run from the repository root in Bash with both Rust targets, GNU linkers and cached Cargo dependencies installed.
Set `QEMU_DIR` if your QEMU 8.2.7 binaries are installed elsewhere.

```bash
qemu=${QEMU_DIR:-/nix/store/5bcjz367k0a1w11xiynawrqp7bf2qxrj-qemu-8.2.7/bin}
out=$(mktemp -d)
mkdir -p "$out"/{lib64,lib/x86_64-linux-gnu}
ln -s /lib64/ld-linux-x86-64.so.2 "$out/lib64/"
ln -s /lib/x86_64-linux-gnu/{libc.so.6,libm.so.6,libgcc_s.so.1,libpthread.so.0,ld-linux-x86-64.so.2} "$out/lib/x86_64-linux-gnu/"

export CARGO_TARGET_RISCV64GC_UNKNOWN_LINUX_GNU_LINKER=riscv64-linux-gnu-gcc
export CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=x86_64-linux-gnu-gcc
export CARGO_TARGET_RISCV64GC_UNKNOWN_LINUX_GNU_RUNNER="taskset -c 4 $qemu/qemu-riscv64 -L /usr/riscv64-linux-gnu"
export CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER="taskset -c 4 $qemu/qemu-x86_64 -L $out"
opts=('/parrot_jit$' --noplot --sample-size 100 --warm-up-time 3 --measurement-time 5 --nresamples 10000)

CRITERION_HOME="$out/rv" cargo +stable bench --offline --locked --target riscv64gc-unknown-linux-gnu \
    --bench vm_execution -- "${opts[@]}" > "$out/riscv-qemu-bench.txt" 2>&1
CRITERION_HOME="$out/x64" cargo +stable bench --verbose --offline --locked --target x86_64-unknown-linux-gnu \
    --bench vm_execution -- "${opts[@]}" > "$out/x86-qemu-bench.txt" 2>&1
echo "Results saved in $out"
```

## Results

The time ratio is `T(qemu-riscv) / T(qemu-x64)`. Values below 1 indicate shorter execution times on RISC-V.

| Run | RISC-V log | x86-64 log | RISC-V shorter / longer | Ratio range |
| --- | --- | --- | ---: | ---: |
| 1 | [riscv-qemu-bench.txt](riscv-qemu-bench.txt) | [x86-qemu-bench.txt](x86-qemu-bench.txt) | 25 / 7 | 0.4204–1.0811 |
| 2 | [riscv-qemu-bench-v2.txt](riscv-qemu-bench-v2.txt) | [x86-qemu-bench-v2.txt](x86-qemu-bench-v2.txt) | 25 / 7 | 0.4555–1.1555 |

[compare-results.xlsx](compare-results.xlsx) lists the execution times (µs), ratios and 95% confidence intervals for all 32 cases in Run 1.
