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
