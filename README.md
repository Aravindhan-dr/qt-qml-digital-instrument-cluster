# qt-qml-digital-instrument-cluster
Real-time 60 FPS digital instrument cluster built with C++ and Qt/QML, driven by live virtual CAN messages with telltale warnings, drive modes, frame-time profiling, and timeout-based fail-safe states.
# Real-Time 60 FPS Digital Instrument Cluster with Fail-Safe CAN Handling

> **Category:** Software (100% Virtual — No Physical Hardware Required)  
> **Stack:** C++17 · Qt 6 / QML · CMake · Virtual CAN / IPC Data Bridge

---

## Problem Statement

Modern vehicles replace mechanical gauges with high-resolution digital instrument clusters that must display speed, RPM, battery/fuel status, gear position, and safety warnings smoothly in real time. Because these displays are safety-relevant, they must:

- Render smoothly at **60 FPS** without UI stutter while processing asynchronous bus updates.
- React immediately to critical vehicle alerts and ADAS warnings.
- Transition cleanly into a **fail-safe fallback state** (e.g., warning telltale + dashed readout) if a virtual ECU stops transmitting or drops frames.

This project implements a **100% software-based C++ / Qt 6 / QML Digital Instrument Cluster** driven by simulated virtual CAN frames, complete with real-time frame-time logging and timeout-based fail-safe logic.

---

## Key Features

- **60 FPS Smooth QML Rendering:** Hardware-accelerated speedometer, tachometer, battery/coolant indicators, gear selector (`P/R/N/D`), and drive-mode themes (`Eco / Normal / Sport`).
- **Asynchronous CAN Backend (C++):** Decoupled data-receiver thread ingests live virtual CAN messages (via UDP/TCP loopback bridge or `QCanBus` virtual plugin) and updates QML properties safely via signals/slots.
- **Telltale & Warning Manager:** Displays prioritized alerts (Check Engine, Low Battery, Over-Temperature, ABS Fault, Forward Collision Warning, Lane Departure).
- **Timeout-Based Fail-Safe State Handling:** Monitors heartbeat timestamps per ECU message ID. If a message times out (e.g., `> 500 ms`), the affected gauge enters a safe degraded display state (`---`) and raises a `COMMS LOST` indicator automatically.
- **Built-In Performance Profiler:** Logs live **FPS, frame time (ms), and message-to-render latency (ms)** to verify smooth real-time operation.

---

## System Architecture

```mermaid
flowchart LR
    A["Virtual CAN Simulator\n(Python / C++ Telemetry & Fault Injector)"] -->|"CAN Frames / Loopback IPC"| B["C++ Backend Engine\n(Parser + Signal/Slot Bridge)"]
    B --> C["Watchdog & Fail-Safe Monitor\n(Heartbeat Timeout > 500 ms)"]
    B --> D["Warning Priority Manager\n(Telltales & ADAS Alerts)"]
    C --> E["Qt 6 / QML 60 FPS UI\n(Gauges, Drive Modes, HUD)"]
    D --> E
    E --> F["Frame-Time & Latency Logger\n(CSV Metrics)"]
```

---

## Repository Structure

```text
qt-qml-digital-instrument-cluster/
├── README.md
├── .gitignore
├── CMakeLists.txt
├── src/
│   ├── main.cpp                   # Qt/QML application entry point
│   ├── vehicle_model.h / .cpp     # QObject exposing live telemetry properties to QML
│   ├── can_receiver.h / .cpp      # Asynchronous virtual CAN / IPC receiver
│   ├── watchdog.h / .cpp          # Per-ECU timeout & fail-safe state handler
│   └── perf_logger.h / .cpp       # Frame-time, FPS & latency logger
├── qml/
│   ├── Main.qml                   # Root cluster window & layout
│   ├── SpeedGauge.qml             # Animated speedometer arc & numeric readout
│   ├── RpmGauge.qml               # Animated tachometer arc
│   ├── TelltaleBar.qml            # Warning icons & fail-safe banners
│   └── InfoPanel.qml              # Gear, drive mode, battery, coolant & FPS overlay
├── simulator/
│   └── virtual_can_sender.py      # Standalone script to stream drive cycles & fault scenarios
└── results/
    └── perf_log_sample.csv        # Sample 60 FPS frame-time log
```

---

## Prerequisites & Setup

1. Install **Qt 6 (Open Source)** with **Qt Quick / QML**, **CMake**, and a C++17 compiler (MSVC on Windows or GCC on Linux).
2. Build the project:
   ```powershell
   git clone https://github.com/<your-username>/qt-qml-digital-instrument-cluster.git
   cd qt-qml-digital-instrument-cluster

   cmake -B build -DCMAKE_BUILD_TYPE=Release
   cmake --build build
   ```
3. Run the cluster UI and start the virtual CAN sender in a second terminal:
   ```powershell
   python simulator/virtual_can_sender.py --mode drive_cycle
   ```

---

## Evaluation Metrics & Results Template

| Metric | Target | Measured Value |
| :--- | :---: | :---: |
| Average Frame Rate (FPS) | `~60 FPS` | *TBD* |
| 95th-Percentile Frame Time (ms) | `<= 16.7 ms` | *TBD* |
| CAN-to-UI Render Latency (ms) | `< 30 ms` | *TBD* |
| Fail-Safe Timeout Detection (ms) | `<= 500 ms` | *TBD* |
| Recovery Time After Signal Restored (ms) | `< 100 ms` | *TBD* |

---

## Roadmap

- [ ] **Step 1:** Set up CMake + Qt 6 / QML skeleton with `VehicleModel`
- [ ] **Step 2:** Design animated `SpeedGauge`, `RpmGauge`, `InfoPanel`, and `TelltaleBar`
- [ ] **Step 3:** Build `can_receiver` and `simulator/virtual_can_sender.py`
- [ ] **Step 4:** Add `watchdog` timeout fail-safe transitions & fault test modes
- [ ] **Step 5:** Log FPS/latency metrics and connect live output from the **UDS Virtual CAN Validator**

---

## Future Enhancements

- Integrate directly with the **Automated UDS (ISO 14229) ECU Diagnostics & Virtual CAN Validator** to render live DTC warning pop-ups.
- Add ADAS visualization overlay (distance to lead vehicle, lane-departure warning) driven by the **CARLA Adaptive Path Planning** pipeline.
- Package as a cross-platform container or embedded Linux framebuffer demo.
