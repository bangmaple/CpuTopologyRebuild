# CpuTopologyRebuild A2 2.2.1: HP ProBook 4 G1i (Arrow Lake) branch

Branch `hp-probook-4-g1i` of a fork of [b00t0x/CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild).
Used on an HP ProBook 4 G1i (Core Ultra 7 255H: 6 P + 8 E + 2 LP E-cores, no Hyper-Threading) running macOS Tahoe with
OpenCore. Full machine setup: https://github.com/bangmaple/HP-PROBOOK-4-G1i-HACKINTOSH

## Lineage

1. Upstream b00t0x 2.0.2, commit `fe58fd8` (base of this branch; the A2 Changelog ends at 2.0.2).
2. **A2** by the author of [change-48/HONOR-MagicBook-Art-14-2025-Hackintosh](https://github.com/change-48/HONOR-MagicBook-Art-14-2025-Hackintosh)
   (`components/09-power-smc-sensors/a2-cputopologyrebuild`, commit `1c7e3e8`): an Arrow Lake H rewrite with
   `ctra2=unifypset|perdie|psetonly` topology modes and the `ctra2_hwp=auto` XCPM HWP patch. Imported unchanged in
   commit `0df14d6`. All credit for A2 goes to its author.
3. **2.2.1 (ours)**: `ctrsmt=off` is honoured on CPUs without Hyper-Threading (commit `99e98e0`).

License (BSD 3-Clause, b00t0x) is unchanged.

## What 2.2.1 changes and why

A2 2.2.0 forces SMT spoofing on CPUs without HT even when `ctrsmt=off` is set, so E-cores and LP E-cores are always
SMT secondaries of a P-core. XNU's x86 dual-queue scheduler idles secondaries while any primary idles, so on this
machine E-cores ran work only after all 6 P-cores were busy (`PSET0 pri=0x3c03`).

With `ctrsmt=off`:
- E-cores are not paired;
- LP E-cores still join pset 0, but as primaries;
- the post-sort reset also runs with 0 pairs, so XNU's own pairing (interleaved APIC order: E c2-c9 under c1) is cleared.

Result: all 16 CPUs are primaries in one pset (`pri=0xffff`), `flat=1` in `A2Status`, `hw.physicalcpu` = 16.
Without `ctrsmt=off` the code path is the same as 2.2.0. Pair it with
[IntelHybridCores 0.5.4-hp](https://github.com/bangmaple/IntelHybridCores/tree/hp-probook-4-g1i), which steers
foreground work to P-cores and background work to E/LP-E cores.

## Boot-args used on the HP

`ctra2=unifypset ctra2_hwp=auto ctrsmt=off`

## Build

```sh
MAC_KERNEL_SDK=/path/to/MacKernelSDK LILU_DIR=/path/to/Lilu/Lilu OUT_DIR=out bash CpuTopologyRebuild/build-clt.sh
```

Command Line Tools only (no Xcode), MacKernelSDK `429305c`, Lilu 1.7.3 headers. The result is byte-identical to the
installed binary:

| Build | sha256 (Contents/MacOS/CpuTopologyRebuild) |
|---|---|
| A2 2.2.1 flat (installed) | `60acc39d6571b918f0ceab3ac9b59666e40db771b540054427897dd0137a0cca` |

The Xcode project is the upstream one and was not used for this build.
