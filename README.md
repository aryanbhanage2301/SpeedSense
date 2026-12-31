# SpeedSense
SpeedSense is an IoT-based dynamic speed advisory system that combines real-time environmental sensing, physics-based calculations, and fuzzy logic to recommend safer vehicle speeds under changing road and weather conditions.

The project combines environmental sensing, physics-based calculations, fuzzy logic, and a decision-fusion mechanism to evaluate driving conditions and determine an appropriate speed advisory.

## 🚀 Project Overview

Conventional speed-limit signs display fixed speed limits regardless of changing weather conditions. During heavy rainfall or reduced visibility, these fixed limits may not adequately reflect the prevailing driving risks.

SpeedSense explores a context-sensitive approach using environmental inputs to assess road conditions and generate speed recommendations.

## ⚙️ System Architecture

The proposed workflow consists of:

1. **Sensor Data Acquisition:** Collects environmental readings such as rainfall and visibility.
2. **Data Preprocessing:** Validates sensor readings and checks data freshness.
3. **Physics Engine:** Designed to evaluate stopping distance and tyre-road friction constraints.
4. **Fuzzy Logic Engine:** Uses Mamdani fuzzy inference to assess environmental risk.
5. **Fusion Engine:** Combines available speed constraints using a deterministic decision mechanism.
6. **Speed Advisory:** Prepares the resulting advisory and communicates its status to the output interface.
7. **Logging:** Records system events and processing information.

### Decision Logic

The intended fusion mechanism selects the lowest available speed constraint:

`V_candidate = min(V_physics, V_fuzzy, V_legal)`

The candidate speed is then rounded down to the configured speed interval.

## 🛠️ Technologies Used

- Python
- Raspberry Pi / EdgeHub architecture
- IoT sensor interfaces
- Mamdani Fuzzy Logic
- Physics-based modelling
- NumPy
- Pandas
- Matplotlib
- Pytest

## 📂 Repository Structure

```text
SpeedSense/
│
├── main.py
├── requirements.txt
├── requirements-dev.txt
│
├── src/
│   ├── application/
│   ├── fusion/
│   ├── fuzzy/
│   ├── physics/
│   ├── preprocessing/
│   ├── output/
│   └── logging/
│
├── speedsense_edge_pkg/
│   └── speedsense_edge/
│
├── tests/
│   ├── application/
│   ├── fusion/
│   ├── fuzzy/
│   ├── physics/
│   ├── preprocessing/
│   └── output/
│
└── docs/
```

## 💻 Installation

Clone the repository:

```bash
git clone <repository-url>
cd SpeedSense
```

Install development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

## ▶️ Running the Simulation

The current command-line runner supports explicitly labelled software simulation.

```bash
PYTHONPATH=.:speedsense_edge_pkg python main.py --simulate --sim-rainfall-mm-h 12 --visibility-m 250 --count 3 --interval 10
```

This example runs three simulation cycles using configured rainfall and visibility values.

**Important:** The current simulation is designed to exercise the software pipeline and fail-closed behaviour. It does not provide production speed recommendations.

## 🧪 Running Tests

Execute the automated test suite:

```bash
python -m pytest -q
```

## 📌 Current Development Status

- Fusion Engine: Implemented.
- Fuzzy Logic Module: Implemented as a demonstration model.
- Physics Production Solver: Pending unresolved model parameters.
- EdgeHub Hardware Integration: Not yet integrated into the main application.
- Raspberry Pi Hardware Validation: Pending.
- End-to-End Production Recommendations: Not enabled.

## 🔮 Future Scope

- Integration of calibrated physical environmental sensors.
- Completion and validation of the physics-based speed model.
- Calibration of fuzzy membership functions and rules.
- Integration and testing on Raspberry Pi hardware.
- Validation under different environmental and road conditions.
- Development of a complete dynamic speed display system.

## ⚠️ Disclaimer

SpeedSense is a research prototype. Its simulation outputs and models are not validated for real-world traffic control or safety-critical speed recommendations.

## 👨‍💻 Project

**SpeedSense – IoT-Based Dynamic Speed Advisory System**

Developed as an engineering research project focused on intelligent transportation systems and environmental road-safety monitoring.
