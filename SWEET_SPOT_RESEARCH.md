# Qualcomm SM8250 Empirical CPU Power & Efficiency Research

This document presents empirical CPU efficiency and power scaling research for the **Qualcomm Snapdragon 865 / 865+ (SM8250 / Kona)** platform across Xiaomi Apollo devices (**Redmi K30S Ultra & Mi 10T Pro**), measured using **`freqbench`** (CPU benchmark by *kdrag0n*).

Each frequency OPP (Operating Performance Point) was benchmarked under strict CPU isolation (`isolcpus`, `nohz_full`, `rcu_nocbs`) measuring isolated CoreMarks, active power in milliwatts (mW), total energy consumed per workload in Joules (J), and ULPMark-CM efficiency (CoreMarks/mJ).

---

## 1. The "Peak Battery Efficiency" Sweet Spot (Lowest Energy / Highest iter/mJ)

If the goal is **minimum battery consumed per task**:

* **Big Cluster (Kryo 585 Gold / Cortex-A77, CPU 4)**: **`825.6 MHz`** (or **`710.4 MHz`**)
  * Draws only **~141 mW** (122 mW at 710.4 MHz).
  * Consumes only **5.06 Joules** to finish the benchmark workload (**peak efficiency: 49.37 iter/mJ**).
* **Prime Core (Kryo 585 Prime / Cortex-A77+, CPU 7)**: **`960.0 MHz`**
  * Draws only **~171 mW**.
  * Consumes only **5.28 Joules** to finish the benchmark workload (**peak efficiency: 47.37 iter/mJ**).
* **Little Cluster (Kryo 585 Silver / Cortex-A55, CPU 0)**: **`1708.8 MHz`**
  * Draws only **~95 mW**.
  * Consumes only **3.77 Joules** to finish the benchmark workload (**peak efficiency: 66.30 iter/mJ**).

---

## 2. The "Performance vs Battery" Sweet Spot (Best Real-World Trade-Off)

If the goal is **snappy speed without destroying battery life**:

* **Big Cluster**: **`1382.4 MHz`**
  * **40% faster** than 825 MHz (21.3s vs 35.7s).
  * Consumes almost the same energy (**5.39 J vs 5.06 J**, only +6% energy for a 40% speed boost!).
* **Prime Core**: **`1305.6 – 1401.6 MHz`**
  * **31% faster** than 960 MHz (21.0s vs 30.7s).
  * Consumes only **5.50 J vs 5.28 J** (+4% energy for a 31% speed boost!).

---

## 3. The "Ceiling / Cliff" (Why We Cap Them at ~1.76 / 1.74 GHz)

* **Big at `1766.4 MHz` & Prime at `1747.2 MHz`**:
  * These are the **last frequency steps before entering the ≥800 mV bracket**.
  * At this point, Big draws **~353 mW** and Prime draws **~369 mW**.
* **What happens immediately above that**:
  * **Big jumps to 1862.4 MHz**: power spikes by **+90 mW (+26%)** for barely a 5% speed bump.
  * **Prime jumps to 2169.6 MHz**: power surges by **+250 mW (+68%)**.
  * At full throttle (**2.419 GHz Big / 2.841 GHz Prime**), power escalates to **675 mW – 984 mW** and wastes **8.2 J – 10.3 J** per workload (nearly **double the energy** of the sweet spot!).

---

## 4. Little Cluster "Race-to-Idle" Dynamics

Counter-intuitively, under-clocking Little cores (Cortex-A55) to 300–500 MHz severely drains battery:
* **300.0 MHz**: Consumes **6.42 J – 9.22 J** (takes 224s; platform static baseline power dominates the prolonged execution).
* **1708.8 MHz**: Consumes only **3.77 J – 4.05 J** (takes 39s; lowest energy on the entire SoC).
* **Takeaway**: Letting Little cores run freely up to 1.70 GHz allows tasks to complete quickly with negligible power (~95 mW), enabling the SoC to enter deep sleep C-states faster.

---

## 5. Full Empirical Frequency & Power Measurements

### Big Cluster (Cortex-A77, CPU 4)
| Frequency (MHz) | Voltage (mV) | Power (mW) | Time (s) | Energy (J) | Efficiency (iter/mJ) | Operating Classification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **710.4** | 588–600 | 122.6 | 41.53 | 5.09 | 49.12 | Peak Battery Efficiency |
| **825.6** | 608–620 | 141.8 | 35.72 | 5.06 | 49.37 | **Absolute Peak Efficiency** |
| 940.8 | 628–640 | 164.0 | 31.31 | 5.13 | 48.69 | High Efficiency |
| 1056.0 | 644–660 | 185.3 | 27.93 | 5.18 | 48.29 | High Efficiency |
| 1171.2 | 664–680 | 212.0 | 25.15 | 5.33 | 46.88 | Mid Range |
| 1286.4 | 680–700 | 235.4 | 22.89 | 5.39 | 46.39 | Performance Sweet Spot |
| **1382.4** | 696–720 | 252.8 | 21.32 | 5.39 | 46.40 | **Best Real-World Trade-Off** |
| 1478.4 | 716–740 | 277.2 | 19.96 | 5.53 | 45.17 | Sustained Upper Limit |
| 1574.4 | 732–760 | 305.7 | 18.76 | 5.73 | 43.60 | Inefficiency Creep Begins |
| 1670.4 | 752–784 | 335.2 | 17.66 | 5.92 | 42.24 | Approaching Knee |
| **1766.4** | 772–804 | 353.2 | 16.71 | 5.90 | 42.35 | **Safe Max Ceiling (Last Sub-800mV)** |
| 1862.4 | 800–824 | 443.9 | 15.84 | 7.03 | 35.57 | **Voltage Cliff (>800 mV surge)** |
| 2419.2 | 912–944 | 675.3 | 12.19 | 8.23 | 30.36 | Thermal/Battery Inefficient Max |

### Prime Cluster (Cortex-A77+, CPU 7)
| Frequency (MHz) | Voltage (mV) | Power (mW) | Time (s) | Energy (J) | Efficiency (iter/mJ) | Operating Classification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 844.8 | 576–588 | 154.7 | 34.87 | 5.39 | 46.35 | Low Power Floor |
| **960.0** | 592–604 | 171.9 | 30.70 | 5.28 | 47.37 | **Absolute Peak Efficiency** |
| 1075.2 | 608–620 | 197.4 | 27.44 | 5.42 | 46.15 | High Efficiency |
| 1190.4 | 620–636 | 219.8 | 24.75 | 5.44 | 45.95 | Mid Range |
| **1305.6** | 632–648 | 241.7 | 22.57 | 5.46 | 45.83 | **Performance Sweet Spot** |
| **1401.6** | 644–660 | 261.6 | 21.04 | 5.50 | 45.42 | **Best Trade-Off Upper** |
| 1516.8 | 660–676 | 297.4 | 19.45 | 5.79 | 43.21 | Moderate Drain |
| 1632.0 | 676–692 | 334.9 | 18.08 | 6.05 | 41.29 | Moderate Drain |
| **1747.2** | 696–708 | 369.1 | 16.87 | 6.23 | 40.15 | **Safe Max Ceiling (Last Sub-800mV)** |
| 2169.6 | 800 | 619.8 | 13.60 | 8.43 | 29.65 | **Voltage Cliff (800 mV surge)** |
| 2841.6 | 904–912 | 927.7 | 10.38 | 9.63 | 25.95 | Extreme Drain Max (~1W Single Core) |

---

## 6. PowerHAL (`powerhint.json`) Implementation Guidelines

Based on these mathematical boundaries:

1. **Min / Floor (`INTERACTION` / Touch Boost)**:
   - Set Big cluster to **`825600 kHz`** and Prime to **`844800 kHz`** (draws only 141 mW and 154 mW while providing snappy UI thread execution).
2. **Ceiling (`SUSTAINED_PERFORMANCE` / General Daily Cap)**:
   - Cap Big cluster to **`1382400 kHz`** (or **`1766400 kHz`** max).
   - Cap Prime core to **`1305600 kHz`** (or **`1747200 kHz`** max).
   - Prevents thermal runaway and eliminates the >800 mV battery cliff.
3. **Little Cluster (`cpu0`)**:
   - Allow Little cores to scale up to **`1708800 kHz`** (peak efficiency, 66 iter/mJ at only 95 mW).
