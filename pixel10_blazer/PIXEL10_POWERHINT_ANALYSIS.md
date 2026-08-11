# Stock Google Pixel 10 ("blazer" - Tensor G5) PowerHAL Analysis

This document provides a comprehensive 10-phase analysis of the official Google Pixel 10 stock `powerhint.json` (5,076 lines).

---

## Phase 1: Core Platform Nodes & `vendor_sched` Architecture (Lines 1–500)

### 1. Platform Domain Idle & Display Early Wakeup
- **`CL1MinResidency` & `CL2MinResidency`**:
  - Paths: `/sys/devices/platform/gs_domain_idle/power-domain-cluster-1-state-0/min-residency-us`
  - Controls the minimum sleep duration required before the hardware cluster enters power collapse state.
- **`DisplayWakeup`**:
  - Path: `/sys/devices/platform/sswrp_dpu@ec00000/ee00000.dc9x00/early_wakeup`
  - Signal sent to DPU (Display Processing Unit) early during touch interaction to wake display pipelines before frame composition.

### 2. 4-Cluster CPU Architecture & Vote Manager
Pixel 10 uses a **4-cluster CPU topology**:
- **Little Cluster (CPU 0–1)**: Base frequencies up to `1632000` kHz.
- **Mid-Low Cluster (CPU 2–4)**: Intermediate performance cluster up to `2400000` kHz.
- **Mid-High Cluster (CPU 5–6)**: High-performance cluster up to `2400000` kHz.
- **Big/Prime Cluster (CPU 7)**: Ultra-performance prime core up to `3168000` kHz.

### 3. Google `sched_pixel` Governor Interface
- **`down_rate_limit_us` & `response_time_ms`**:
  - Configured per policy (Policy 0, 2, 5, 7).
  - Prevents rapid frequency downscaling during micro-pauses in touch scrolling, eliminating scroll lag.

### 4. `vendor_sched` Advanced Scheduler Features
- **`CPUUtilThreshold` & `CPUDVFSHeadroom`**: Dynamic DVFS headroom multipliers across all 8 cores.
- **`TARampupMultiplier` & `AdpfRampupMultiplier`**: ADPF (Android Dynamic Performance Framework) ramp-up multipliers for top-app UI threads.
- **`CPUSkipMask`, `SysGroupCfsSkipMask`, `TaGroupCfsSkipMask`**: Bitmasks controlling which cores are excluded for background (`sys`) vs UI (`ta`) thread placement.
- **`BGUClampMax` & `Dex2oatUClampMaxBoost`**: Restricts background tasks (`bg`) and dex2oat compilation threads from consuming max CPU capacity.

---

## Phase 2: Granular Thread Group uclamp & Fabric Interconnects (Lines 501–1000)

### 1. `uclamp_min_on_nice` Priority Scaling
- **`TAUclampMinOnNiceEnable` & `TAUclampMinOnNiceMid/HighValue`**:
  - Paths: `/proc/vendor_sched/groups/ta/uclamp_min_on_nice_*`
  - Dynamically adjusts top-app UI thread uclamp boost based on thread `nice` priority levels (e.g. `nice` 110/119 vs 128/130).
  - High priority UI threads receive higher uclamp floor (`826` / 1024), guaranteeing 120 FPS frame timing.

### 2. Camera Daemon Granular Cpusets
- **`CDCpuset`, `CDHighCpusetCpus`, `CDMidCpusetCpus`, `CDMidHighCpusetCpus`**:
  - Fine-grained CPU affinity assignments for camera processing daemon sub-groups (`0-1`, `2-6`, `2-7`, `0-7`).
  - Isolates real-time camera viewfinder frame capture from post-processing HDR/AI threads.

### 3. Trusty TEE & PMU (Performance Monitoring Unit) SPC Adaptation
- **`TRUSTY_HIGH` & `TRUSTY_VIRTIO_HIGH`**: Boosts kernel workqueue priority for Trusty Secure OS (Fingerprint / Keymaster / Widevine DRM).
- **`PMU_*_SPC_THRESHOLD` & `PMU_*_LIMIT_FREQ`**: Real-time hardware PMU cycle counter thresholds regulating frequency scaling on Policy 0, 2, 5, 7.

### 4. DSU (DynamIQ Shared Unit) & Interconnect Fabrics
- **`DsuMinFreq` / `DsuMaxFreq`**:
  - Path: `/sys/devices/platform/200c0780.dsufreq/devfreq/...`
  - Scales ARM DSU (L3 cache cluster interconnect) up to **2.18 GHz** during heavy multi-core bursts.
- **Fabric Nodes**: `FabmedFreq`, `FabhbwFreq`, `InftcuFreq`, `FabsyssFreq`, `IrmGmcFreq` control internal SoC high-bandwidth bus vote managers.
- **`PA_KILL`**: Proactive vendor memory killer (`reclaim_kb` up to 512MB) triggered during high-res camera shot processing.

---

## Phase 3: ISP Clock Voting, Thermal Powercap Bypass & `LAUNCH` Hint Anatomy (Lines 1001–1500)

### 1. Thermal Skin Powercap Bypass
- **`CPU_*_TSKIN_BYPASS`**:
  - Path: `/sys/class/powercap/gpc:0:0:X/power_limit_bypass_msec`
  - Temporarily bypasses skin thermal power limits for `500ms`–`2000ms` during burst operations (app launch, photo processing) without triggering thermal throttling.

### 2. Camera ISP & Storage Subsystem Scaling
- **`ISPFEFreq`, `ISPBEFreq`, `ISPBEMaxFreq`**: Scales Tensor Image Signal Processor (ISP) Front-End and Back-End hardware clocks up to **711 MHz**.
- **`UfsManualGc` & `UfsManualGcHold`**:
  - Triggers UFS flash storage manual garbage collection pause/resume during app launches to eliminate I/O blocking.
- **`KswapdUclampMin`**: Boosts `kswapd` kernel memory reclamation daemon priority when memory pressure is detected.

### 3. Anatomical Breakdown of Google's `LAUNCH` PowerHint (Lines 1285–1500)
When an app is launched, Google triggers a **1500ms** multi-subsystem burst:
- **CPUs**: All 4 clusters set to max frequency (`9999999`).
- **Interconnect Bus**: `InftcuFreq`, `FabsyssFreq`, `FabhbwFreq`, `IrmGmcFreq` boosted to maximum (`9999999999`).
- **DSU (L3 Interconnect)**: Floor set to **1.84 GHz** (`DsuMinFreq`).
- **Governor Rate Limits**: `down_rate_limit_us` increased to **20,000 µs** (20ms) across all clusters, preventing CPU frequency drops during layout inflation.
- **GPU**: Floor boosted to **576 MHz**.
- **uclamp_min_on_nice**: Floor raised to **826/1024** for UI launch threads.

---

## Phase 4: Extended Launch, Display Transitions & ADPF First Frame Boosts (Lines 1501–2000)

### 1. `LAUNCH_EXTEND` (2000ms Post-Launch Boost)
- **Dex2oat Uclamp Boost**: Raises `Dex2oatUClampMaxBoost` to **615/1024** for 2000ms following app launch so background JIT/AOT dex2oat compilation completes rapidly without starving foreground UI rendering.

### 2. `DISPLAY_CHANGE` (Screen Fold / Rotation / Refresh Rate Switch)
- **Duration**: **1500ms**
- **uclamp Floor**: Raises `TAUClampBoost` to **720/1024** and `FGUClampBoost` to **259/1024**.
- **Interconnects**: Sets `DsuMinFreq` to **1.84 GHz** and `IrmGmcFreq` to max (`9999999999`), eliminating UI stutter during screen orientation or refresh rate changes (60Hz <-> 120Hz).

### 3. ADPF (Android Dynamic Performance Framework) First Frame Pacing
- **`ALL_ADPF_SESSIONS_FIRST_FRAME` & `PER_ADPF_SESSION_FIRST_FRAME`**:
  - Triggers **33ms** micro-boosts (exact 30 FPS / 60 FPS frame time window).
  - Forces `GPUPowerOn = "on"`, sets `GPUMinFreq` to **396 MHz** for 50ms, and unlocks DSU interconnect (`DsuMaxFreq = 9999999999`) for 33ms to render the initial frame instantly.

### 4. `DISPLAY_INACTIVE` Aggressive Power Savings
When the screen is turned off or display becomes inactive:
- Drops cluster min residency (`CL1MinResidency` / `CL2MinResidency`) to **10ms**, letting hardware enter deep CPU power collapse immediately.
- Resets CPU down rate limits to **500 µs** (instant frequency drop).
- Triggers UFS Flash Storage **Manual Garbage Collection (`UfsManualGc`)** during idle sleep.

---

## Phase 5: Camera Subsystem Scaling & `GAME` Mode Engineering (Lines 2001–2500)

### 1. `CAMERA_LAUNCH` & Processing Pipeline Isolation
- **uclamp Floor**: Sets `CAMUClampBoost` to **765/1024** for 1000ms.
- **Cpuset Isolation**: Assigns `CDCpuset` to cores **2–7** (Mid and Big cores only), isolating camera viewfinder algorithms from Little core latency (`0–1`).
- **ISP Hardware Clocks**: Boosts `IspBeClockMinFreq` and `GswClockMinFreq` to **666 MHz**, and interconnect fabrics (`FabmedFreq` / `FabhbwFreq`) to **480 MHz**.

### 2. Camera Thermal Profiles
- `CAMERA_STREAMING_EXTREME` / `HIGH` / `STANDARD` set property `vendor.thermal.VIRTUAL-SKIN-CPU-*.profile = "camera"`, forcing the thermal engine to use camera-specific skin dissipation curves.

### 3. Comprehensive `GAME` Mode Engineering (Lines 2317–2500)
During gaming sessions, Google prioritizes **thermal sustainability + steady 120 FPS frame timing**:
- **Tapered DVFS Headroom**: `CPUTaperedDVFSHeadroomEnable = 1` smooths CPU frequency transitions, eliminating micro-stutters caused by sudden frequency spikes.
- **Thermal Heat Reduction**: Sets `down_rate_limit_us` back to **500 µs** across all clusters so CPUs drop frequency immediately during non-rendering game frames.
- **Task Packing & Migration**: Enables `NPITaskPacking = 1`, `AutoMigrationMarginsEnable = 1`, and `AutoDvfsHeadroomEnable = 1`.
- **Rampup Suppression**: Lowers `TARampupMultiplier` and `AdpfRampupMultiplier` down to **2**, preventing unnecessary high-voltage CPU spikes during steady-state rendering.
- **`DisableSchedSetAffinityMask = 1`**: Blocks third-party game engines from hardcoding bad CPU affinity masks.

---

## Phase 6: Google Camera (GCam) Tiered HDR+ Photo Capture (Lines 2501–3000)

### 1. `GCA_CAMERA_SHOT_*` Tiered Photo Capture Architecture
Google divides photo processing into **ranked CPU/GPU tiers** depending on workload:
- **`GCA_CAMERA_SHOT_ALLCPU`**: Night Sight / Astrophotography burst. Locks Big core at **3.16 GHz** (`3168000` kHz) and Mid cores at max (`9999999`) for **3000ms**.
- **Tiered Ranks (`RANK1`, `RANK2`, `RANK3`)**:
  - Dynamically lowers capture frequency floor (`2.59 GHz` -> `2.45 GHz` -> `2.20 GHz`) if device thermal skin temperature is elevated, avoiding sudden camera app crashes.

### 2. GPU-Accelerated Image Demosaicing
- **`GCA_CAMERA_SHOT_GPU_EXTREME`**:
  - Unlocks GPU floor to **691 MHz** (`691000000` Hz) for 3000ms during raw OpenCL GPU demosaicing and AI noise reduction.

### 3. Thermal Severe Camera Mitigation
- **`CAMERA_THERMAL_SEVERE_BOOST`**:
  - Expands `CDCpuset` to all 8 cores (`0–7`) and reduces `CAMUClampBoost` floor to `250`, permitting continued camera operation under high ambient heat without system shutdown.

### 4. Lens Zoom Micro-Pacing
- **`CAMERA_ZOOMING_BOOST`**:
  - 100ms micro-boost setting `CDPreferIdle = 1` when switching camera lenses or zooming, preventing viewfinder lag.

---

## Phase 7: Camera Streaming & Video Recording Optimization (Lines 3001–3500)

### 1. `CAMERA_STREAMING_EXTREME` & `HIGH` (4K 60FPS Video Recording)
- **Property Flag**: `vendor.powerhal.camerarunning = 1`
- **CPUSkipMask = 0x83**: Excludes CPU 0, 1, and 7 from general scheduling, confining camera frame processing strictly to Mid cores (**CPU 2–6**). This keeps Prime CPU 7 cool so 4K 60FPS video recording can run for hours without thermal shutdown.
- **PMU Cycle Throttling**: Caps PMU cycle limits (`PMU_BIG_LIMIT_FREQ = 1152000` kHz) to maintain sustained thermal equilibrium.

### 2. Video I/O Boost Suppression
- **`PerTaskMaxIowaitBoost = 0`**:
  - Disables CPU I/O wait frequency boosting while recording video. When video buffers flush to UFS storage, CPUs stay at efficient frequencies rather than spiking to high voltage states.

### 3. Memory & DSU Interconnects
- **Memory & DSU Interconnects**: `DsuMinFreq = 537 MHz` and `IrmGmcFreq = 1.344 GHz` guarantee dedicated memory bus throughput for video encoders.

---

## Phase 8: Standard Streaming, Low-Power Camera & Video Calls (Lines 3501–4000)

### 1. `CAMERA_STREAMING_STANDARD` (1080p 30FPS Video Recording)
- **Controlled Frequency Caps**: Caps `PMU_BIG_LIMIT_FREQ = 1152000` kHz and `PMU_MIDHIGH_LIMIT_FREQ = 1401000` kHz.
- Prevents thermal throttling during long 1080p video recording sessions while maintaining steady 30 FPS.

### 2. `CAMERA_STREAMING_LOW` (Barcode Scanner / QR Code / Background Camera)
- Caps `CPUBigClusterMaxFreq` at **1.76 GHz** and `CPUMidLowClusterMaxFreq` at **1.53 GHz**.
- Sets `CPUUtilThreshold` to `1280 1280...` across all 8 cores to prevent unnecessary inter-cluster task migrations during lightweight camera operations.

### 3. `CAMERA_STREAMING_VIDEO_CALL` (WhatsApp / Telegram / Google Meet)
Google created a dedicated hint specifically for **VoIP Video Calls**:
- **`TAPreferHighCap = 1`**: Prioritizes UI responsiveness for video call overlays.
- **`CPUBigClusterMaxFreq = 2.07 GHz` (`2073000` kHz)**: Caps Prime core frequency to prevent hand-held thermal discomfort during multi-hour video calls.

---

## Phase 9: Biometrics Boosts, Android Auto & 5-Tier Battery Saver (Lines 4001–4500)

### 1. Biometric Authentication Latency Boosts
- **`FP_BOOST` (Fingerprint Scanner Touch)**:
  - **1000ms burst**: Unlocks Prime CPU 7 to **3.16 GHz**, raises Trusty TEE workqueues (`TRUSTY_HIGH = 1` / `TRUSTY_VIRTIO_HIGH = 1`), and bypasses thermal powercaps for 1s.
- **`FP_STORAGE_ACCESS`**: Raises `TAUClampBoost` floor to **720/1024** and `DsuMinFreq` to **1.84 GHz** while retrieving biometric templates from secure storage.
- **`FACE_UNLOCK_BOOST`**: **500ms burst** locking Mid cores to **1.78 GHz** for rapid camera face detection.

### 2. Google's 5-Tier Stepped Battery Saver Architecture
Rather than a single static battery saver cap, Google created **5 progressive throttling tiers (50%, 60%, 70%, 80%, 90%)**:
- **Big Cluster Caps**: `1.59 GHz` (50%) -> `1.92 GHz` (60%) -> `2.20 GHz` (70%) -> `2.45 GHz` (80%) -> `2.93 GHz` (90%).
- **Mid Cluster Caps**: `1.40 GHz` (50%) -> `1.53 GHz` (60%) -> `1.78 GHz` (70%) -> `1.93 GHz` (80%) -> `2.40 GHz` (90%).
- **`TjOffset = 1`**: Enables thermal offset (`offset_enable`) on the TMU thermal manager during battery saver mode.

### 3. `AUTOMOTIVE_PROJECTION` (Android Auto Mode)
- Sets property `vendor.powerhal.mode.aa = 1` when connected to Android Auto head units, adjusting display rendering and H.264 video projection throughput.

---

## Phase 10: Thermal Degradation Rules & Closed-Loop ADPF Engine (Lines 4501–5076)

### 1. Progressive Thermal Throttling Matrix
Google defines multi-stage thermal mitigation actions:
- **`THERMAL_VIRTUAL-SKIN-HINT_LIGHT`**: Restricts `Dex2oatThreads` to **5** on cores `0,1,2,3,4`.
- **`THERMAL_VIRTUAL-SKIN-HINT_MODERATE`**: Restricts `Dex2oatThreads` to **2** on cores `0,1` (Little cores only).
- **`THERMAL_VIRTUAL-SKIN-HINT_CRITICAL`**: Restricts `Dex2oatThreads` to **1** core and revokes all thermal powercap bypasses (`CPU_*_TSKIN_BYPASS = 0`).
- **Background Throttling**: Drops `BGUClampMax` to **10/1024** for 30 minutes (`1800000` ms) when thermal level reaches `SEVERE`.

### 2. Closed-Loop ADPF (Android Dynamic Performance Framework) PID Engine
At the bottom of `powerhint.json`, Google configures the **ADPF PID closed-loop feedback controller**:
- **120 FPS Profile (`DISPLAY_PRI_0_120FPS`)**:
  - Target frame window: **8.33 ms** (`ReportingRateLimitNs = 83333330`).
  - Proportional & Derivative gains: `PID_Po = 2.0`, `PID_Pu = 0.6`, `PID_Do = 500.0`.
  - Dynamically adjusts `uclamp.min` between **231** and **722** based on real-time jank detection (`HBoostModerateJankThreshold = 2`, `HBoostSevereJankThreshold = 8`).
- **60 FPS Profile (`DISPLAY_PRI_0_60FPS`)**:
  - Target frame window: **16.6 ms** (`ReportingRateLimitNs = 166666660`).
  - GPU Capacity Boost Max: `25000`.
- **SurfaceFlinger & System UI Profiles**:
  - Closed-loop PID engine dynamically boosts `SurfaceFlinger` (`SF_PROFILE`) and `System UI` (`SYSTEM_UI_PROFILE`) uclamp levels up to **730/1024** whenever frame deadline misses are detected.

---

## Summary & Architectural Conclusion

Google's Pixel 10 PowerHAL (`powerhint.json`) is a state-of-the-art **multi-tier closed-loop power management system**:
1. **Dynamic Frame Pacing**: Uses closed-loop PID control (ADPF) to adjust uclamp floors frame-by-frame instead of locking static high frequencies.
2. **Thermal Sustainability**: Combines 5-tier battery saver levels, ISP clock scaling, and proactive thermal skin bypasses to maintain sustained peak performance without overheating.
3. **App & Hardware Isolation**: Isolates camera viewfinders, audio rendering, and background compilations into dedicated cpusets and preferred idle core masks.
