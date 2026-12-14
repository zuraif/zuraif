### Zuraif Ahmed

Electronics & Communication Engineer — control systems, custom RF/PCB hardware, and signal-processing ML.  
From KiCad schematics and B-Rep CAD enclosures to real-time state observers and embedded C++ firmware.

[zuraif.github.io](https://zuraif.github.io/) · [LinkedIn](https://www.linkedin.com/in/ahmed-zuraif) · [zuraifruk@gmail.com](mailto:zuraifruk@gmail.com)

![LASTLINK v5.0 Exploded ISO 128 Assembly and Shaded CAD](./assets/lastlink-cad-composite.png)

### Selected Systems

| System | Domain | Verified Engineering Specs |
| :--- | :--- | :--- |
| [**LASTLINK**](https://github.com/zuraif/LASTLINK) | Embedded · RF · CAD | `ESP32-DevKitC-38P` + `Ra-02` (`SX1278`, 433 MHz LoRa) + `NEO-6M` + `SSD1306` OLED; 44-byte packed binary protocol (keyed `FNV-1a` MAC, `DIO0` Light Sleep wake, `192.168.4.1` triage AP); `65.0 × 118.0 mm` 2-layer `1.60 mm` FR-4 KiCad 8 PCB; `71.50 × 124.50 × 31.60 mm` PETG + 3 mm kerf-compensated (`0.15 mm`) acrylic enclosure. |
| [**Agentic-Skills**](https://github.com/zuraif/Agentic-Skills) | EDA · CAD Automation | `pcbmaker` (KiCad 8+ `pcbnew`, `kicad-cli`, FreeRouting `.dsn`, ERC/DRC/parity gates, Gerbers/STEP) and `cad-techpack` (`params.json` SSOT, `CadQuery` B-Rep `.step`/`.stl`, `ezdxf` R12 kerf `.dxf`, `Typst`/`VTK` A3 `ISO 128` / `ISO 2768-m` 3-sheet PDFs). |
| **CSTR Fault Observer** *(MIT)* | Control · DAQ | 4-state (`CA`, `CB`, `T`, `Tj`) nonlinear chemical reactor ODE & real-time digital DAQ observer-residual framework (`Tr`, `Tj`, `Ca`, `Cb`) for disturbance-decoupled fault isolation in `Python` (`SciPy`, `NumPy`) and `MATLAB / Simulink`. |
| **PCG / Cardiac Classifier** | DSP · ML | Adaptive `pwelch` PSD bandpass denoising + `db6` 4-level Stationary Wavelet Transform (`50–150 Hz` / `150–400 Hz`) segmentation in `MATLAB`, paired with `MFCC` feature extraction and `Python` supervised ML (`94.6%` accuracy across 5 classes, `1,000` samples, `80:20` split). |

### Core Stack

- **Embedded & RF:** `Embedded C/C++` (`Arduino-ESP32`, `PlatformIO`) · `ESP32-WROOM-32` · `STM32` · `SX1278` (433 MHz LoRa) · `NEO-6M` GNSS · `VSPI` / `I2C` / `UART` / `CAN`
- **EDA & Mechanical CAD:** `KiCad 8+` (`kicad-cli`, `pcbnew`, FreeRouting, Gerbers/STEP) · `CadQuery` (`OCP` B-Rep `.step`/`.stl`) · `ezdxf` (kerf `.dxf`) · `Typst` / `VTK` (`ISO 128` / `ISO 2768-m`) · `Onshape`
- **Control, DSP & ML:** `Python` (`NumPy`, `SciPy`) · `MATLAB / Simulink` · `LabVIEW DAQ` · `SWT` (`db6`) & `pwelch` DSP · `MFCC` supervised ML · `Gazebo`
<p align="center">
  <img src="./assets/github-banner.png" alt="Zuraif Ahmed — Embedded Hardware, RF & Control Systems Engineer" width="100%" />
</p>

<p align="left">
  <a href="https://zuraif.github.io/"><img src="https://img.shields.io/badge/Portfolio-zuraif.github.io-0f172a?style=flat-square&logo=googlechrome&logoColor=38bdf8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ahmed-zuraif"><img src="https://img.shields.io/badge/LinkedIn-ahmed--zuraif-0f172a?style=flat-square&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
  <a href="mailto:zuraifruk@gmail.com"><img src="https://img.shields.io/badge/Email-zuraifruk%40gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
  <img src="https://img.shields.io/badge/MIT_Manipal-Research_Intern-111827?style=flat-square" alt="MIT Manipal" />
  <img src="https://img.shields.io/badge/DRDO_LRDE-Top_80_Nationwide-111827?style=flat-square" alt="DRDO LRDE" />
  <img src="https://img.shields.io/badge/B.Tech_ECE-9.00%2F10_GPA-111827?style=flat-square" alt="GPA" />
</p>

Electronics & Communication Engineer building **custom KiCad PCBs**, **parametric B-Rep enclosures**, **deterministic C++ RF firmware**, and **real-time state observers**—from schematic capture and CAD tolerance stack-ups to embedded execution.

---

### Flagship Systems

#### 📡 [LASTLINK — Decentralized 433 MHz LoRa Mesh](https://github.com/zuraif/LASTLINK) · [Case Study ↗](https://zuraif.github.io/#/projects/lastlink-lora-mesh)
Zero-infrastructure off-grid emergency handheld running **symmetric peer-to-peer C++ firmware** (`ESP32` + `Ra-02 SX1278` + `NEO-6M` + `SSD1306`), where every unit acts simultaneously as field node, relay, and offline `192.168.4.1` Wi-Fi triage host. Engineered a **44-byte packed binary protocol** (`1.1 cm` fixed-point GPS, keyed `FNV-1a` MAC, `32-entry` ring buffer, `DIO0` Light-Sleep wake) on a **`65.0 × 118.0 mm` 2-layer KiCad 8 PCB** housed in a **`71.50 × 124.50 × 31.60 mm` PETG + `0.15 mm` kerf-compensated acrylic enclosure**.
`Embedded C++` · `ESP32` · `433 MHz LoRa` · `KiCad 8` · `CadQuery / STEP`

<p align="center">
  <img src="./assets/lastlink-cad-composite.png" alt="LASTLINK v5.0 Exploded ISO 128 Assembly and Shaded CAD" width="100%" />
</p>

#### ⚙️ [Agentic-Skills — Deterministic EDA & Mechanical CAD Automation](https://github.com/zuraif/Agentic-Skills)
Modular automation pipelines turning engineering specifications into verified manufacturing outputs. **`pcbmaker`** drives `KiCad 8+` (`pcbnew`, `kicad-cli`, FreeRouting `.dsn`) with automated ERC/DRC/netlist parity gates, Gerbers, and `.step` exports; **`cad-techpack`** compiles a single-source `params.json` into `CadQuery` B-Rep `.step`/`.stl` solids, `ezdxf` R12 kerf-compensated `.dxf` profiles, and `Typst`/`VTK` A3 `ISO 128` / `ISO 2768-m` 3-sheet PDF drawings.
`KiCad CLI` · `Python` · `CadQuery (OCP)` · `ezdxf` · `Typst / VTK`

#### 🎛️ [CSTR Fault Observer & Isolation Framework](https://zuraif.github.io/#/projects/mit-reactor-observer) *(Research Intern — MIT Manipal)*
4-state (`CA`, `CB`, `T`, `Tj`) nonlinear chemical reactor ODE model paired with a **real-time digital DAQ observer-residual pipeline** (`Tr`, `Tj`, `Ca`, `Cb`) for disturbance-decoupled sensor and actuator fault isolation.
`Nonlinear Control` · `State Observers` · `Python (SciPy / NumPy)` · `MATLAB / Simulink` · `LabVIEW DAQ`

#### 🫀 [PCG / Cardiac Anomaly Classifier](https://zuraif.github.io/#/projects/ecg-cardiac-ml)
Multi-resolution phonocardiogram denoising and classification pipeline combining adaptive `pwelch` PSD bandpass filtering and `db6` 4-level Stationary Wavelet Transform (`50–150 Hz` / `150–400 Hz`) in `MATLAB` with `MFCC` feature extraction and `Python` supervised ML—achieving **94.6% accuracy** across 5 cardiac classes (`1,000` samples, `80:20` split).
`MATLAB DSP` · `Wavelet Transform (db6)` · `MFCC` · `Python ML`

---

### Core Engineering Stack

- **Embedded & RF:** `C/C++` (`Arduino-ESP32`, `PlatformIO`) · `ESP32` · `STM32` · `SX1278` (433 MHz LoRa) · `NEO-6M` GNSS · `VSPI` / `I2C` / `UART` / `CAN`
- **EDA & Mechanical CAD:** `KiCad 8+` (`kicad-cli`, `pcbnew`, FreeRouting, Gerbers/STEP) · `CadQuery` (`OCP` B-Rep) · `ezdxf` · `Typst` / `VTK` (`ISO 128` / `ISO 2768-m`) · `Onshape`
- **Control, DSP & Simulation:** `MATLAB / Simulink` · `Python` (`NumPy`, `SciPy`) · `LabVIEW DAQ` · `SWT` & `pwelch` DSP · `Gazebo`
