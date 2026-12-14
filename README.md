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
