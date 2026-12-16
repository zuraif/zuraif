<p align="center">
  <a href="https://zuraif.github.io/">
    <img src="./assets/github-banner.png" alt="Zuraif Ahmed — Electronics & Communication Engineer | Control Systems, Embedded RF, KiCad PCB & B-Rep CAD" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://zuraif.github.io/"><img src="https://img.shields.io/badge/Portfolio-zuraif.github.io-0d1117?style=for-the-badge&logo=googlechrome&logoColor=38bdf8" alt="Portfolio" /></a>
  <a href="https://zuraif.github.io/resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0d1117?style=for-the-badge&logo=readthedocs&logoColor=34d399" alt="Resume PDF" /></a>
  <a href="https://www.linkedin.com/in/ahmed-zuraif"><img src="https://img.shields.io/badge/LinkedIn-ahmed--zuraif-0d1117?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
  <a href="mailto:zuraifruk@gmail.com"><img src="https://img.shields.io/badge/Email-zuraifruk%40gmail.com-0d1117?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MIT_Manipal-Research_Intern_(2026)-161b22?style=flat-square&labelColor=0d1117" alt="MIT Manipal Research Intern" />
  <img src="https://img.shields.io/badge/DRDO_LRDE-Top_80_Nationwide-161b22?style=flat-square&labelColor=0d1117" alt="DRDO LRDE Top 80" />
  <img src="https://img.shields.io/badge/VTU_ECE-9.00%2F10_GPA_(Distinction)-161b22?style=flat-square&labelColor=0d1117" alt="VTU ECE 9.00 GPA" />
  <img src="https://img.shields.io/badge/ECE_Forum_Head-300%2B_Student_Teams-161b22?style=flat-square&labelColor=0d1117" alt="ECE Forum Head" />
</p>

---

### Who I Am

I am **Zuraif Ahmed**, a final-year **Electronics & Communication Engineering** undergraduate (`9.00 / 10` GPA, First Class with Distinction) based in **Bengaluru / Manipal, India**. I engineer deterministic hardware-to-software systems from first principles—bridging **custom KiCad PCBs**, **parametric B-Rep CAD enclosures**, **bare-metal C++ RF firmware**, and **real-time state observers & signal-processing ML**.

| Embedded & RF Hardware | Deterministic EDA & B-Rep CAD | Control, DSP & Signal ML |
| :--- | :--- | :--- |
| Custom 2-layer **KiCad 8** boards (`65×118 mm`), **433 MHz LoRa** (`SX1278`), **ESP32 / STM32**, `VSPI`/`I2C`/`UART`/`CAN`, packed binary RF protocols, `DIO0` Light-Sleep power budgeting. | Code-as-CAD pipelines in **CadQuery (OCP)**, **ezdxf** kerf-compensated laser profiles, **Typst / VTK** `ISO 128` / `ISO 2768-m` A3 sheets, and **kicad-cli** ERC/DRC parity gates. | Nonlinear state-space **fault observers** validated on live **LabVIEW DAQ** loops, **MATLAB / Simulink**, **SWT (`db6`) + `pwelch`** denoising, **MFCC** ML, and **Gazebo** robotics. |

---

### Flagship Systems & Research

#### 01 · [LASTLINK — Decentralized 433 MHz LoRa Mesh Handheld](https://github.com/zuraif/LASTLINK)
> [`Repository`](https://github.com/zuraif/LASTLINK) · [`Interactive Digital Twin ↗`](https://sites.google.com/view/lastlinkdt/full-page-embed) · [`Firmware (LASTLINK.cpp)`](https://github.com/zuraif/LASTLINK/blob/main/firmware/LASTLINK.cpp) · [`Hardware Spec`](https://github.com/zuraif/LASTLINK/blob/main/docs/HARDWARE_DESIGN.md) · [`Mechanical Spec`](https://github.com/zuraif/LASTLINK/blob/main/docs/MECHANICAL_SPEC.md) · [`3D Case Study ↗`](https://zuraif.github.io/#/projects/lastlink-lora-mesh)

Zero-infrastructure off-grid emergency communicator running **100% symmetric peer-to-peer C++ firmware** (`ESP32-DevKitC` + `Ra-02 SX1278` + `NEO-6M` GNSS + `SSD1306` OLED), where every handheld acts simultaneously as a field node, multi-hop relay, and offline `192.168.4.1` Wi-Fi triage host.

- **RF Protocol & Firmware:** Strict **44-byte packed binary `LoRaPacket`** (`1.1 cm` fixed-point `latE7`/`lonE7`, keyed `FNV-1a` MAC `0xA55A9C39`, `32-entry` duplicate ring buffer, `60–240 ms` randomized relay backoff, `DIO0` Light-Sleep wake at `~0.8 mA`).
- **Shield v5.0 PCB & Slim Enclosure:** `65.0 × 118.0 mm` (`R5`, `1.60 mm` FR-4) 100% THT KiCad 8 carrier PCB (`275` copper segments, `36` vias, `156` pads) inside a **`71.50 × 124.50 × 31.60 mm`** PETG chassis with `3.0 mm` `0.15 mm`-kerf-compensated clear cast acrylic plates and `N52` magnetic front access.

<p align="center">
  <a href="https://github.com/zuraif/LASTLINK">
    <img src="./assets/lastlink-cad-composite.png" alt="LASTLINK v5.0 Exploded ISO 128 Assembly and Shaded CAD" width="100%" />
  </a>
</p>

---

#### 02 · [Agentic-Skills — Deterministic EDA & Mechanical CAD Pipelines](https://github.com/zuraif/Agentic-Skills)
> [`Repository`](https://github.com/zuraif/Agentic-Skills) · [`pcbmaker/SKILL.md`](https://github.com/zuraif/Agentic-Skills/blob/main/pcbmaker/SKILL.md) · [`cad-techpack/SKILL.md`](https://github.com/zuraif/Agentic-Skills/blob/main/cad-techpack/SKILL.md)

Reusable engineering automation workflows that convert parametric specifications into fabrication-ready, gate-verified manufacturing packages for AI coding agents:

- **`pcbmaker`:** End-to-end `KiCad 8+` automation (`pcbnew`, `kicad-cli`, FreeRouting `.dsn`, GND copper pours) enforcing preflight checks, zero-violation ERC/DRC schematic parity gates, Gerbers, Excellon drills, `.pos`, and `.step` exports.
- **`cad-techpack`:** Single-source `params.json` compilation into watertight **CadQuery (`OCP`)** `.step`/`.stl` solids, **ezdxf** R12 kerf-compensated `.dxf` profiles, shaded **VTK** renders, and **Typst** 3-sheet A3 `ISO 128` / `ISO 2768-m` PDFs with BOM & IQC sign-off.

<p align="center">
  <a href="https://github.com/zuraif/Agentic-Skills">
    <img src="./assets/agentic-skills-pipeline.png" alt="Agentic-Skills pcbmaker and cad-techpack Verification Pipeline" width="100%" />
  </a>
</p>

---

#### 03 · Control Systems Research & Signal-Processing ML
> [`MIT CSTR Observer Case Study ↗`](https://zuraif.github.io/#/projects/mit-reactor-observer) · [`Cardiac ML Case Study ↗`](https://zuraif.github.io/#/projects/ecg-cardiac-ml)

- **CSTR Fault Observer & Isolation *(Research Intern — MIT Manipal, Jan–Aug 2026)*:** Built a 4-state (`CA`, `CB`, `Tr`, `Tj`) nonlinear chemical reactor ODE model and validated a **disturbance-decoupled functional observer-residual framework** in real time against physical reactor trajectories via **LabVIEW DAQ**, **MATLAB / Simulink**, and **Python**.
- **Cardiac Anomaly Classifier *(Shortlisted Project — `94.6%` Accuracy)*:** Multi-resolution denoising and classification pipeline combining adaptive **`pwelch` PSD** filtering and **`db6` 4-level Stationary Wavelet Transform** (`50–150 Hz` / `150–400 Hz`) in `MATLAB` with **`MFCC`** feature extraction and `Python` supervised ML across **5 cardiac anomaly classes** (`1,000` samples, `80:20` split).

<p align="center">
  <a href="https://zuraif.github.io/#/projects/mit-reactor-observer">
    <img src="./assets/control-dsp-panel.png" alt="MIT Manipal CSTR 4-State Fault Observer and Cardiac SWT/MFCC Pipeline" width="100%" />
  </a>
</p>

---

### Selected Builds & Open-Source Index

| Project / Repo | Domain | Highlights & Verified Outcomes | Links |
| :--- | :--- | :--- | :--- |
| **`LASTLINK`** | Embedded · RF · CAD | Symmetric 433 MHz LoRa mesh, 44B MAC protocol, Shield v5.0 PCB & digital twin | [`GitHub`](https://github.com/zuraif/LASTLINK) · [`Digital Twin`](https://sites.google.com/view/lastlinkdt/full-page-embed) |
| **`Agentic-Skills`** | EDA · CAD Automation | `pcbmaker` (KiCad CLI/DRC) + `cad-techpack` (CadQuery/ISO 128 A3 tech packs) | [`GitHub`](https://github.com/zuraif/Agentic-Skills) · [`pcbmaker`](https://github.com/zuraif/Agentic-Skills/blob/main/pcbmaker/SKILL.md) |
| **`zuraif.github.io`** | Interactive Portfolio | React 19 + Three.js interactive Shield v5.0 3D STEP/trace inspector & telemetry hero | [`GitHub`](https://github.com/zuraif/zuraif.github.io) · [`Live Site`](https://zuraif.github.io/) |
| **IIT Bombay e-Yantra** | Robotics · Control | Autonomous pick-and-place navigation in Ubuntu verified via Gazebo rigid-body physics | [`Case Study`](https://zuraif.github.io/#/projects/eyantra-robotics) |
| **Smart Waste IoT** | Embedded IoT *(Finalist)* | Deterministic 3-sensor loop (ultrasonic, capacitive, proximity) with cross-talk threshold filtering | [`Case Study`](https://zuraif.github.io/#/projects/smart-waste-iot) |
| **Contactless Faucet** | Embedded Actuation | IR proximity + time-action relay pump driver eliminating chatter & touchpoints | [`Case Study`](https://zuraif.github.io/#/projects/contactless-faucet) |

---

### Core Engineering Stack

- **Embedded & RF:** `C` · `Embedded C++` (`Arduino-ESP32`, `PlatformIO`) · `ESP32` · `STM32` · `Raspberry Pi` · `SX1278` (433 MHz LoRa) · `NEO-6M` GNSS · `VSPI` / `I2C` / `UART` / `CAN` / `BLE`
- **EDA & Mechanical CAD:** `KiCad 8+` (`kicad-cli`, `pcbnew`, FreeRouting, Gerbers/STEP) · `CadQuery` (`OCP` B-Rep) · `ezdxf` · `Typst` / `VTK` (`ISO 128` / `ISO 2768-m`) · `Onshape` · `Proteus`
- **Control, DSP & Simulation:** `MATLAB / Simulink` · `Python` (`NumPy`, `SciPy`) · `LabVIEW DAQ` · `State-Space Observers` · `SWT (db6)` & `pwelch` DSP · `MFCC ML` · `Gazebo` · `Verilog HDL`

---

<p align="center">
  <sub>
    <a href="https://zuraif.github.io/">zuraif.github.io</a> ·
    <a href="https://zuraif.github.io/resume.pdf">Resume (PDF)</a> ·
    <a href="https://www.linkedin.com/in/ahmed-zuraif">LinkedIn</a> ·
    <a href="mailto:zuraifruk@gmail.com">zuraifruk@gmail.com</a>
  </sub>
</p>
