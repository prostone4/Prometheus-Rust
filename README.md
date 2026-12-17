<div align="center">

<img src="assets/logo.png" alt="Prom-Rust logo" width="220" />

<h1>Prom-Rust</h1>

<p>
  <strong>Rust port of the Prometheus Lua obfuscator</strong><br>
  Lua 5.1 &bull; Luau &bull; Register VM &bull; Control Flow Flattening &bull; String Encryption<br>
  <strong>Version 1.1</strong>
</p>

</div>

---

**Prom-Rust** is a Lua obfuscator written in Rust. It is a fork of
[Prometheus](https://github.com/prometheus-lua/Prometheus), the original
pure-Lua obfuscator by Elias Oelschner, converted to Rust by **LeakD**.

Site: [leakd.fr](https://leakd.fr)

The obfuscation pipeline follows Prometheus: AST transformations, register VM
virtualization, control-flow flattening, constant encryption and the rest of
the Lua-specific passes. The output format and step semantics match the Lua
reference.

Version 1.1 introduces a reworked VM for better performance.

> Based on Prometheus by Elias Oelschner, https://github.com/prometheus-lua/Prometheus

Supported targets:

- **Lua 5.1**
- **Luau**

---

## Quick Start

The folder contains a prebuilt release binary and the source of the obfuscator.

```bash
# Obfuscate a script with the Strong preset
leakD-rs.exe --preset Strong --seed 42 --out out.lua input.lua

# Medium preset
leakD-rs.exe --preset Medium --out out.lua input.lua
```

Run the output with `lua51` or `luau`:

```bash
lua51 out.lua
luau out.lua
```

### Build from source

```bash
cd src
cargo build --release
# binary: src/target/release/leakD-rs.exe
```

`src/` holds the obfuscator only: `prom-core` (library) and `prom-cli`
(`leakD-rs` binary). It contains no tests or benches.

---

## Folder layout

```
obfuscateur/
├── leakD-rs.exe          prebuilt release binary
├── README.md
├── assets/
│   ├── logo.png
│   ├── bench-obfuscation.png
│   └── bench-obfuscation.json
├── out/
│   ├── script.lua          original test script
│   └── script.strong.luau  same script, Strong preset, seed 42
└── src/                    obfuscator source
    ├── Cargo.toml
    ├── prom-core/
    └── prom-cli/
```

---

## Options

Options match the Prometheus CLI:

| Option | Description |
|---|---|
| `--preset, --p <name>` | Minify, Weak, Cff, Vmify, Medium, Strong |
| `--config, --c <file>` | Custom config (Lua table or JSON) |
| `--out, --o <file>` | Output path |
| `--source-map <file>` | Write a source map |
| `--source-map-no-sources` | Omit embedded source text |
| `--Lua51` / `--LuaU` | Force the target runtime |
| `--pretty` | Pretty print output |
| `--nocolors` | Disable colored logs |
| `--seed <n>` | Reproducible output (Rust addition) |
| `--version, -v` | Print version |
| `--help, -h` | Show help |

Presets: **Minify, Weak, Cff, Vmify, Medium, Strong**.

---

## Example

### Input

```lua
-- out/script.lua
local eggs = {
  "mini-egg 1/3: you found the string table",
  "mini-egg 2/3: the VM dispatch is just a switch",
  "mini-egg 3/3: flag{deobf_baby_ez}",
}
print("deobf baby ez ")
```

### Obfuscated output

`out/script.strong.luau` is the same script obfuscated with `--preset Strong --seed 42`
(43,585 bytes, 17,717% of the source). It runs on Lua 5.1, LuaJIT and Luau and
prints `deobf baby ez `.

---

## Benchmark

Obfuscation-time comparison of the full CLI (parse, transform, emit, write):
PrometheusRust (`leakD-rs.exe`, seed 1) against the Lua reference
(`Prometheus/cli.lua`, Lua 5.1). Each entry is the median of 3 interleaved
alternating runs (ABBA) over 6 scripts per preset (the benchmark chunk plus the
five small test scripts). Lower time is better; speedup is Lua / Rust.

![Obfuscation-time speedup: Rust vs Lua](assets/bench-obfuscation.png)

### Comparison scores by preset (sorted by geometric-mean speedup)

| preset | files | PrometheusRust total (ms) | Prometheus Lua total (ms) | speedup geomean | speedup total | wins | speedup range |
|---|---:|---:|---:|---:|---:|---:|---:|
| Strong | 6 | 472.963 | 9360.154 | **20.24x** | 19.79x | 6/6 | 18.09x-22.94x |
| Medium | 6 | 443.026 | 7164.327 | **16.10x** | 16.17x | 6/6 | 15.61x-16.74x |
| Minify | 6 | 37.886 | 346.274 | **9.16x** | 9.14x | 6/6 | 8.61x-9.62x |
| Vmify | 6 | 162.759 | 1602.400 | **9.04x** | 9.85x | 6/6 | 6.51x-13.82x |
| Weak | 6 | 230.869 | 721.765 | **3.03x** | 3.13x | 6/6 | 2.60x-3.96x |
| Cff | 6 | 157.945 | 480.243 | **2.99x** | 3.04x | 6/6 | 2.75x-3.51x |

**Overall score: 7.91x geometric-mean speedup, 13.07x on summed time, 36/36 wins against Prometheus Lua.**

### Per-file results (sorted by preset order, then file name)

| preset | file | PrometheusRust (ms) | Prometheus Lua (ms) | speedup | size ratio (Rust/Lua) |
|---|---|---:|---:|---:|---:|
| Minify | closures.lua | 6.901 | 61.107 | **8.86x** | 1.754x |
| Minify | leakD-benchmark.lua | 7.203 | 63.880 | **8.87x** | 1.441x |
| Minify | matrix.lua | 5.901 | 56.481 | **9.57x** | 1.595x |
| Minify | primes.lua | 6.535 | 56.277 | **8.61x** | 1.726x |
| Minify | script.lua | 5.468 | 52.607 | **9.62x** | 1.302x |
| Minify | state-machine.lua | 5.878 | 55.922 | **9.51x** | 1.511x |
| Weak | closures.lua | 35.565 | 109.439 | **3.08x** | 6.534x |
| Weak | leakD-benchmark.lua | 52.757 | 208.653 | **3.96x** | 3.834x |
| Weak | matrix.lua | 40.744 | 112.913 | **2.77x** | 6.668x |
| Weak | primes.lua | 32.659 | 100.257 | **3.07x** | 5.836x |
| Weak | script.lua | 32.112 | 83.424 | **2.60x** | 7.567x |
| Weak | state-machine.lua | 37.032 | 107.079 | **2.89x** | 6.571x |
| Cff | closures.lua | 22.872 | 66.621 | **2.91x** | 9.324x |
| Cff | leakD-benchmark.lua | 38.428 | 134.833 | **3.51x** | 3.894x |
| Cff | matrix.lua | 27.421 | 75.497 | **2.75x** | 8.837x |
| Cff | primes.lua | 23.414 | 69.484 | **2.97x** | 7.523x |
| Cff | script.lua | 20.178 | 59.318 | **2.94x** | 13.657x |
| Cff | state-machine.lua | 25.632 | 74.490 | **2.91x** | 9.378x |
| Vmify | closures.lua | 22.295 | 178.481 | **8.01x** | 1.731x |
| Vmify | leakD-benchmark.lua | 40.528 | 560.217 | **13.82x** | 0.926x |
| Vmify | matrix.lua | 29.011 | 295.312 | **10.18x** | 1.276x |
| Vmify | primes.lua | 22.968 | 180.154 | **7.84x** | 1.683x |
| Vmify | script.lua | 22.205 | 144.542 | **6.51x** | 2.010x |
| Vmify | state-machine.lua | 25.752 | 243.694 | **9.46x** | 1.419x |
| Medium | closures.lua | 55.230 | 892.691 | **16.16x** | 0.477x |
| Medium | leakD-benchmark.lua | 129.755 | 2172.326 | **16.74x** | 0.389x |
| Medium | matrix.lua | 81.239 | 1268.050 | **15.61x** | 0.440x |
| Medium | primes.lua | 56.690 | 917.615 | **16.19x** | 0.472x |
| Medium | script.lua | 49.348 | 792.005 | **16.05x** | 0.509x |
| Medium | state-machine.lua | 70.764 | 1121.640 | **15.85x** | 0.450x |
| Strong | closures.lua | 58.627 | 1258.346 | **21.46x** | 0.367x |
| Strong | leakD-benchmark.lua | 140.471 | 2540.650 | **18.09x** | 0.392x |
| Strong | matrix.lua | 85.280 | 1657.929 | **19.44x** | 0.397x |
| Strong | primes.lua | 61.988 | 1272.286 | **20.52x** | 0.361x |
| Strong | script.lua | 50.387 | 1156.088 | **22.94x** | 0.369x |
| Strong | state-machine.lua | 76.210 | 1474.855 | **19.35x** | 0.406x |

## License and attribution

Prom-Rust is based on Prometheus by Elias Oelschner,
https://github.com/prometheus-lua/Prometheus, and is distributed under the
Prometheus License (see `src/LICENSE`).

Any product or service that uses or integrates this software must include the
attribution:

```text
Based on Prometheus by Elias Oelschner, https://github.com/prometheus-lua/Prometheus
```

Obfuscated output files produced by the tool do not need to carry this notice.
