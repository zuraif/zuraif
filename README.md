<p align="center">
  <a href="https://zuraif.github.io/">
    <img src="./assets/github-banner.png" alt="Zuraif Ahmed — Embedded Hardware, RF & Control Systems Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://zuraif.github.io/"><img src="https://img.shields.io/badge/Portfolio-zuraif.github.io-0d1117?style=for-the-badge&logo=googlechrome&logoColor=38bdf8" alt="Portfolio" /></a>
  <a href="https://zuraif.github.io/resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0d1117?style=for-the-badge&logo=readthedocs&logoColor=34d399" alt="Resume PDF" /></a>
  <a href="https://www.linkedin.com/in/ahmed-zuraif"><img src="https://img.shields.io/badge/LinkedIn-ahmed--zuraif-0d1117?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
  <a href="mailto:zuraifruk@gmail.com"><img src="https://img.shields.io/badge/Email-zuraifruk%40gmail.com-0d1117?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
</p>

---

### Engineering Focus

**Electronics & Communication Engineer** based in **Bengaluru, India**, building end-to-end hardware and control systems—from custom KiCad PCBs and parametric B-Rep enclosures to bare-metal C++ RF firmware and real-time state observers. Track record includes real-time chemical reactor fault isolation research at **MIT Manipal** and national selection for **DRDO LRDE** (Top 80 nationwide).

| Embedded & RF Hardware | Deterministic EDA & B-Rep CAD | Control, DSP & Signal ML |
| :--- | :--- | :--- |
| Custom 2-layer **KiCad 8** boards (`65×118 mm`), **433 MHz LoRa** (`SX1278`), **ESP32 / STM32**, `VSPI`/`I2C`/`UART`/`CAN`, packed binary RF protocols, `DIO0` Light-Sleep power budgeting. | Code-as-CAD pipelines in **CadQuery (OCP)**, **ezdxf** kerf-compensated laser profiles, **Typst / VTK** `ISO 128` / `ISO 2768-m` A3 sheets, and **kicad-cli** ERC/DRC parity gates. | Nonlinear state-space **fault observers** validated on live **LabVIEW DAQ** loops, **MATLAB / Simulink**, **SWT (`db6`) + `pwelch`** denoising, **MFCC** ML, and **Gazebo** robotics. |

---

### Flagship Systems & Research

#### 01 · [LASTLINK — Decentralized 433 MHz LoRa Mesh Handheld](https://github.com/zuraif/LASTLINK)

<table>
  <tr>
    <td width="34%" align="center" valign="middle">
      <a href="https://github.com/zuraif/LASTLINK">
        <img src="https://raw.githubusercontent.com/zuraif/LASTLINK/main/docs/images/lastlink_enclosure_assembled.png" alt="LASTLINK v5.0 Assembled Node in Dual-Clear Enclosure" width="250" />
      </a>
      <br />
      <sub><strong>Assembled Node</strong> · Slim 31.6 mm Dual-Clear Enclosure</sub>
    </td>
    <td width="66%" valign="top">
      <p>
        Zero-infrastructure off-grid emergency communicator running <strong>symmetric peer-to-peer C++ firmware</strong>—every handheld acts simultaneously as a field node, autonomous multi-hop relay, and offline <code>192.168.4.1</code> Wi-Fi triage portal.
      </p>
      <p>
        <a href="https://github.com/zuraif/LASTLINK"><img src="https://img.shields.io/badge/GitHub-zuraif%2FLASTLINK-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8" alt="LASTLINK Repository" /></a>
        <a href="https://sites.google.com/view/lastlinkdt/full-page-embed"><img src="https://img.shields.io/badge/Live_Demo-Interactive_Digital_Twin-0d1117?style=for-the-badge&logo=googlechrome&logoColor=34d399" alt="Interactive Browser Digital Twin" /></a>
      </p>
      <ul>
        <li><strong>Custom 2-Layer KiCad 8 PCB:</strong> <code>65 × 118 mm</code> FR-4 carrier integrating <code>ESP32-DevKitC</code>, <code>433 MHz Ra-02</code> (<code>SX1278</code>) LoRa, <code>NEO-6M</code> GPS + ceramic patch, <code>SSD1306</code> OLED, and <code>103450</code> LiPo power via <code>TP4056</code>.</li>
        <li><strong>Deterministic Code-as-CAD:</strong> Parametric <code>CadQuery</code> B-Rep <code>STEP</code>/<code>STL</code> enclosure, <code>0.15 mm</code> kerf-compensated laser <code>DXF</code>s, and a 3-sheet <code>ISO 128</code> A3 <a href="https://github.com/zuraif/LASTLINK/blob/main/hardware/exports/LASTLINK_TechPack.pdf">TechPack PDF</a>.</li>
        <li><strong>Unified ESP32 Arduino C++ Firmware &amp; Digital Twin:</strong> 44-byte packed binary mesh protocol (keyed <code>FNV-1a</code> MAC, <code>DIO0</code> Light-Sleep wake) paired with the <a href="https://sites.google.com/view/lastlinkdt/full-page-embed">Interactive Browser Digital Twin ↗</a>.</li>
      </ul>
      <p>
        <sub>
          <a href="https://github.com/zuraif/LASTLINK">Repository</a> ·
          <a href="https://sites.google.com/view/lastlinkdt/full-page-embed">Live Digital Twin ↗</a> ·
          <a href="https://github.com/zuraif/LASTLINK/blob/main/firmware/LASTLINK.cpp">Firmware (<code>LASTLINK.cpp</code>)</a> ·
          <a href="https://github.com/zuraif/LASTLINK/blob/main/hardware/exports/LASTLINK_TechPack.pdf">ISO 128 TechPack PDF</a> ·
          <a href="https://github.com/zuraif/LASTLINK/blob/main/docs/HARDWARE_DESIGN.md">Hardware Spec</a> ·
          <a href="https://zuraif.github.io/#/projects/lastlink-lora-mesh">3D Case Study ↗</a>
        </sub>
      </p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/zuraif/LASTLINK/blob/main/docs/HARDWARE_DESIGN.md">
        <img src="https://raw.githubusercontent.com/zuraif/LASTLINK/main/docs/images/lastlink_pcb_front.png" alt="LASTLINK Shield v5.0 Front PCB (F.Cu UI & GPS Patch)" width="250" />
      </a>
      <br />
      <strong>Front PCB (<code>F.Cu</code> — UI &amp; GNSS Patch)</strong>
      <br />
      <sub><code>0.96"</code> I2C OLED · <code>25×25 mm</code> GPS ceramic patch over solid GND · <code>SEL</code>/<code>NXT</code>/<code>SOS</code> switches · buzzer &amp; status LED</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/zuraif/LASTLINK/blob/main/docs/HARDWARE_DESIGN.md">
        <img src="https://raw.githubusercontent.com/zuraif/LASTLINK/main/docs/images/lastlink_pcb_rear.png" alt="LASTLINK Shield v5.0 Rear PCB (B.Cu ESP32, Ra-02 433 MHz, TP4056, LiPo)" width="250" />
      </a>
      <br />
      <strong>Rear PCB (<code>B.Cu</code> — MCU, 433 MHz RF &amp; Power)</strong>
      <br />
      <sub>38-pin <code>ESP32-DevKitC</code> · <code>Ra-02 SX1278</code> (SMA coax) · <code>NEO-6M</code> GNSS · <code>TP4056</code> USB-C charger · <code>103450</code> LiPo</sub>
    </td>
  </tr>
</table>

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
