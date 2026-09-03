# Qualcomm SM8250 CPU Frequency Architecture & PowerHAL Research

This repository documents the CPU frequency scaling architecture for Snapdragon 865 / 865+ (SM8250 / Kona) devices, explaining how kernel drivers dynamically register scaling frequencies, how Android's `libperfmgr` PowerHAL interacts with sysfs nodes via `powerhint.json`, and the exact frequency OPP tables required to avoid system bootloops.

---

## 1. SM8250 CPU Frequency Architecture

On Qualcomm SM8250 platforms, CPU scaling frequencies are **not static devicetree arrays**. Instead, Qualcomm utilizes the **EPSS (Enhanced Power State Selection) / OSM** hardware architecture.

- **Driver**: `qcom-cpufreq-hw.c` ([`qcom-cpufreq-hw.c`](./qcom-cpufreq-hw.c))
- **Sysfs Interface**: `freq_table.c` ([`freq_table.c`](./freq_table.c)) / `cpufreq.c` ([`cpufreq.c`](./cpufreq.c))

At boot time, `qcom-cpufreq-hw.c` reads the factory-calibrated hardware Look-Up Table (LUT) directly from the EPSS/OSM registers for each CPU cluster and registers the available frequency steps into:
- `/sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies` (Little Cluster)
- `/sys/devices/system/cpu/cpu4/cpufreq/scaling_available_frequencies` (Big Cluster)
- `/sys/devices/system/cpu/cpu7/cpufreq/scaling_available_frequencies` (Prime Cluster)

---

## 2. SM8250 Frequency Table (OPP)

Only the following exact values (in kHz) are registered by `qcom-cpufreq-hw.c` into the kernel's scaling table:

### **Little Cluster (CPU 0–3, Kryo 585 Silver / Cortex-A55)**
`300000`, `480000`, `576000`, `691200`, `787200`, `883200`, `979200`, `1075200`, `1171200`, `1248000`, `1344000`, `1420800`, `1516800`, `1612800`, `1708800`, `1804800`

### **Big Cluster (CPU 4–6, Kryo 585 Gold / Cortex-A77)**
`710400`, `825600`, `921600`, `1017600`, `1094400`, `1190400`, `1286400`, `1382400`, `1478400`, `1574400`, `1670400`, `1766400`, `1862400`, `1958400`, `2054400`, `2150400`, `2227200`, `2323200`, `2419200`

### **Prime Cluster (CPU 7, Kryo 585 Prime / Cortex-A77 Prime)**
`844800`, `960000`, `1075200`, `1190400`, `1305600`, `1401600`, `1516800`, `1632000`, `1747200`, `1862400`, `1977600`, `2073600`, `2169600`, `2265600`, `2361600`, `2457600`, `2553600`, `2649600`, `2745600`, `2841600` *(up to 3091200 on SM8250-AC / 865+)*

---

## 3. `libperfmgr` & `powerhint.json` Integration

Android's `hardware.google.power-libperfmgr` PowerHAL reads `configs/powerhint.json` to control CPU cluster limits based on interaction events (`LAUNCH`, `CAMERA_SHOT`, `SUSTAINED_PERFORMANCE`, `LOW_POWER`, etc.).

### **Rules for `powerhint.json`**:
1. **Valid Frequency Strings**: Every frequency specified in `"Values"` or an `"Action"`'s `"Value"` MUST match an exact integer in the kernel table above.
2. **Sentinel `"9999999"`**: Used by `libperfmgr` for boost hints to target the hardware maximum dynamically.
3. **Invalid Values Cause Bootloops**: If a frequency string (e.g., `1500000` or `2000000`) does not exist in the hardware LUT, writes to `scaling_min_freq` or `scaling_max_freq` fail, causing `android.hardware.power-service` to throw unhandled exceptions or trigger kernel panics.

---

## 4. Kernel Source Code Proof Files

Included in this repository are raw kernel source files extracted from `kernel/oneplus/sm8250`:

- [`qcom-cpufreq-hw.c`](./qcom-cpufreq-hw.c): Qualcomm EPSS hardware cpufreq driver initializing hardware LUTs.
- [`freq_table.c`](./freq_table.c): Linux cpufreq frequency table validator & sysfs exporter (`scaling_available_frequencies_show`).
- [`cpufreq.c`](./cpufreq.c): Core Linux kernel CPU frequency scaling subsystem.

---

## 5. Empirical Power & Efficiency Research (`freqbench`)

For detailed empirical benchmark data, CoreMarks/mJ curves, energy measurements, and sweet spots measured using kdrag0n's `freqbench` on SM8250, see:

👉 **[`SWEET_SPOT_RESEARCH.md`](./SWEET_SPOT_RESEARCH.md)**: Full breakdown of peak battery efficiency points, performance/battery trade-offs, voltage cliffs, and PowerHAL tuning rules.

