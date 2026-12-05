# DriveTrace — Multi-Sensor Speed History and Pre-Stop Event Recorder

DriveTrace is an embedded systems project designed to monitor vehicle speed, detect speed-limit exceedances and preserve journey information for later analysis.

Conventional speedometers display a vehicle's current speed but do not necessarily retain information about its previous movement. When a vehicle stops, important information about its speed immediately before stopping may be lost.

DriveTrace addresses this challenge by combining multi-sensor data collection, real-time speed monitoring, event recording and journey history analysis. The system is designed around the ESP32-S3 microcontroller, with a browser-based dashboard for monitoring and reviewing recorded information.

The project explores practical applications of embedded systems, Internet of Things (IoT), sensor integration and data integrity in transportation safety.

## Project Objectives

- Monitor vehicle speed in real time.
- Detect configured speed-limit exceedances.
- Preserve speed information immediately before a vehicle stops.
- Record complete vehicle journeys for subsequent analysis.
- Integrate multiple sensors for movement and speed assessment.
- Explore tamper-evident mechanisms for recorded events.
- Develop an accessible dashboard for reviewing vehicle telemetry.
- Support standalone vehicle monitoring without continuous computer connectivity.

## Key Features

- Real-time speed monitoring dashboard.
- Configurable speed-limit alerts.
- Automatic stop-event detection.
- Pre-stop speed recording.
- Recent peak speed tracking.
- Real-time speed history visualization.
- Complete journey recording.
- CSV data import and export.
- HMAC-SHA256 event integrity verification.
- Simulated multi-sensor telemetry.
- Browser-based TFT display preview.
- ESP32-S3 firmware examples.
- Virtual hardware simulation using Wokwi.

## System Architecture

DriveTrace combines embedded hardware, sensor data processing, local storage and a software dashboard.

### 1. Wheel Speed Measurement

A Hall-effect sensor detects magnetic pulses generated as the vehicle's wheel rotates.

The intended embedded system calculates vehicle speed using the wheel circumference and the timing or frequency of detected pulses.

The magnet rotates with the wheel, while the Hall-effect sensor remains securely mounted on the stationary vehicle frame.

### 2. Multi-Sensor Monitoring

The proposed system integrates additional sensors to provide complementary movement information.

- **Hall-effect sensor:** Measures wheel rotation.
- **Inertial Measurement Unit (IMU):** Measures acceleration and movement.
- **GPS module:** Provides an independent speed estimate when a valid GPS fix is available.
- **Real-Time Clock (RTC):** Provides timestamps for recorded events.

Differences between sensor readings can help identify potential measurement inconsistencies, although they do not independently establish sensor tampering.

### 3. Pre-Stop Event Recording

One of the central features of DriveTrace is its ability to preserve speed information before a vehicle comes to a stop.

When a stop event is detected, the system records:

- Event timestamp.
- Speed immediately preceding the stop.
- Recent peak speed.
- Configured speed limit.
- Speed-limit exceedance status.
- Recent speed history.

This information allows users to review vehicle movement even after the current speed has returned to zero.

### 4. Journey Recording

DriveTrace supports complete journey recording rather than monitoring individual events alone.

The software records timestamped speed samples and provides a historical overview of vehicle movement, including journey duration, estimated distance and peak speed.

The proposed standalone embedded implementation uses a microSD card to retain journey information without requiring continuous connectivity to a computer.

### 5. Data Integrity

The software prototype implements HMAC-SHA256 to verify the integrity of locally generated event records.

This mechanism helps detect changes to protected records after their creation.

However, the current implementation uses a locally stored demonstration key and does not provide certified or hardware-backed evidence of vehicle speed.

External CSV files are explicitly identified as unverified imports.

## Hardware Components

The proposed embedded implementation uses the following components:

| Component | Purpose |
|---|---|
| ESP32-S3 | Main microcontroller and sensor processing |
| Hall-effect sensor | Wheel rotation detection |
| Wheel magnet | Generates magnetic detection pulses |
| IMU | Acceleration and movement monitoring |
| GPS module | Independent speed estimation |
| 2.4-inch TFT display | On-vehicle speed and event information |
| RTC module | Event and journey timestamps |
| microSD card module | Local journey data storage |
| Power supply | Standalone system operation |

## Technologies Used

| Category | Technologies |
|---|---|
| Embedded Systems | ESP32-S3, Arduino |
| Programming | Python, C/C++, JavaScript |
| Frontend | HTML, CSS, JavaScript |
| Sensor Integration | Hall-effect sensor, IMU, GPS |
| Communication | USB serial telemetry, local HTTP |
| Data Storage | CSV, JSON, microSD |
| Data Integrity | HMAC-SHA256 |
| Hardware Simulation | Wokwi |
| Software Testing | Python unittest |
| Version Control | Git, GitHub |

## DriveTrace Dashboard

The browser-based dashboard provides an interactive environment for monitoring and reviewing vehicle speed information.

Its main functions include:

- Live vehicle speed display.
- Configurable speed-limit monitoring.
- Recent 30-second speed history.
- Peak speed tracking.
- Latest stop-event information.
- Historical event records.
- Complete journey visualization.
- Journey duration and estimated distance.
- CSV import and export.
- On-vehicle TFT display preview.

The dashboard supports simulated telemetry and recorded sample data, allowing the software to be demonstrated without physical hardware.

## Installation and Usage

### Requirements

- Python 3
- Modern web browser
- Windows PowerShell or a compatible terminal

The standard simulation mode does not require external Python dependencies, an internet connection or physical sensors.

### 1. Clone the Repository

```bash
git clone https://github.com/Chuks400/DriveTrace_System.git
cd DriveTrace_System
```

### 2. Start the Application

```bash
python main.py
```

On Windows, the Python launcher can also be used:

```powershell
py main.py
```

Open your browser and visit:

http://127.0.0.1:8765

### 3. Run the Automatic Demonstration

Select **Run automatic demonstration** from the dashboard.

The demonstration generates simulated acceleration, speed-limit exceedance, braking and stopping events.

Users can inspect the resulting speed history, pre-stop records and journey information.

### 4. Replay Simulated Hardware Telemetry

```bash
python main.py --replay-hardware
```

This mode replays synthetic sensor packets representing Hall-effect sensor, IMU and GPS information.

The dashboard identifies the data source as **OFFLINE REPLAY** to distinguish simulated measurements from physical sensor readings.

### 5. USB Serial Integration

Install the optional hardware dependencies:

```bash
pip install -r requirements-hardware.txt
```

Start the serial receiver:

```bash
python main.py --serial-port COM5
```

Replace `COM5` with the appropriate serial port for your device.

Physical USB telemetry integration requires compatible firmware and hardware validation.

## Virtual Hardware Simulation

DriveTrace includes an ESP32-S3 virtual circuit for hardware development and experimentation using Wokwi.

The simulation files are available in:

```text
hardware/wokwi/
```

| File | Description |
|---|---|
| `sketch.ino` | ESP32-S3 firmware |
| `diagram.json` | Virtual circuit configuration |
| `libraries.txt` | Required Arduino libraries |

To configure the simulation, open [Wokwi ESP32-S3](https://wokwi.com/projects/new/esp32-s3) and import the corresponding project files.

The virtual circuit is designed to support:

- Automatic driving demonstrations.
- Simulated acceleration.
- Simulated braking.
- Stop-event generation.
- Wheel pulse generation.
- Speed-limit warnings.
- TFT speed visualization.
- Sensor and storage interface experimentation.

The virtual wheel generates synthetic electrical pulses to represent wheel rotation.

The Wokwi environment and PC dashboard are separate components and do not automatically exchange telemetry.

See the [Wokwi Simulation Guide](hardware/wokwi/README.md) for additional information.

## Journey Data Format

DriveTrace stores journey information using structured CSV records.

Example:

```csv
timestamp_utc,speed_kmh,source,gps_speed_kmh,wheel_pulses,imu_ax_g,imu_ay_g,imu_az_g
2026-11-23T10:30:00+00:00,12.50,HARDWARE,12.20,5,0.02,0.00,0.98
```

This example illustrates the expected data format rather than a verified physical measurement.

The recorded information can support speed history visualization, movement analysis and journey reconstruction.

Imported CSV files must contain valid chronological timestamps and nonnegative speed values.

Estimated journey distance is calculated from sampled speed measurements and should not be interpreted as a calibrated odometer reading.

## Project Structure

| File or Directory | Description |
|---|---|
| `main.py` | Local application server, simulation and telemetry API |
| `drivetrace_core.py` | Speed monitoring, stop-event detection and integrity verification |
| `journey_store.py` | Journey recording and CSV storage |
| `static/` | Dashboard interface and visualization |
| `hardware/` | ESP32-S3 firmware and hardware examples |
| `hardware/wokwi/` | Virtual embedded hardware simulation |
| `docs/` | Technical documentation and hardware integration guides |
| `tests/` | Automated software tests |
| `samples/` | Fictional journey and telemetry samples |
| `data/` | Locally generated event records and journey information |
| `HARDWARE_LIST.md` | Hardware component specifications |

## Software Testing

Run the automated test suite from the project directory:

```bash
python -m unittest discover -s tests -v
```

The software prototype passed **24 automated tests on November 23, 2026**, covering:

- Stop-event recording.
- Event integrity verification.
- Simulated telemetry processing.
- Journey recording.
- CSV import validation.
- HTTP API functionality.

These results establish the functionality of the tested software components but do not replace physical hardware testing, sensor calibration or device safety validation.

## Implementation Status

| Component | Status |
|---|---|
| Real-time browser dashboard | Implemented |
| Speed-limit alerts | Implemented |
| Pre-stop event recording | Implemented |
| Journey history | Implemented |
| CSV import and export | Implemented |
| Local HMAC-SHA256 verification | Implemented |
| Synthetic sensor telemetry | Implemented |
| Browser TFT display | Implemented as a preview |
| Wokwi circuit | Configured; diagram validation completed |
| ESP32-S3 firmware | Starter implementation available |
| Physical sensor integration | Requires hardware validation |
| Standalone embedded logging | Requires hardware validation |
| Physical vehicle calibration | Pending in the documented version |

## Privacy and Security

DriveTrace is designed to retain journey information locally.

Locally generated event records, journey histories and integrity verification keys are stored within the `data/` directory.

This directory is excluded from version control to prevent the accidental publication of private journey information and cryptographic keys.

External journey files are treated as unverified data sources.

Future hardware implementations require secure key management, device-side integrity protection and additional security testing.

## Potential Applications

- Electric bicycle speed monitoring.
- Vehicle journey analysis.
- Transportation safety research.
- Configurable speed-limit monitoring.
- Embedded vehicle telemetry.
- Internet of Things research.
- Fleet monitoring research.
- Sensor-based movement analysis.
- Pre-stop event reconstruction.
- Embedded systems education.

## Current Limitations

DriveTrace is an academic embedded systems prototype rather than a certified vehicle monitoring or traffic enforcement device.

The documented software demonstration uses simulated or replayed sensor information. Physical speed measurement requires appropriate hardware integration and calibration.

The current integrity mechanism cannot independently establish the authenticity of imported journey records or guarantee that physical measurements have not been manipulated.

GPS accuracy, sensor positioning, wheel circumference, sampling frequency, power stability and environmental conditions may affect the performance of a physical implementation.

The system's speed-limit alerts are based on user-configured thresholds and do not independently determine applicable traffic regulations.

## Future Development

- Complete standalone ESP32-S3 hardware integration.
- Physical TFT display integration.
- Wireless telemetry and remote monitoring.
- Real-time microSD journey recording.
- Improved multi-sensor speed estimation.
- Hardware-backed cryptographic protection.
- Secure device identity and authentication.
- Advanced tamper detection.
- GPS-based journey mapping.
- Mobile dashboard integration.
- Power consumption optimization.
- Extended physical vehicle testing.

## Hardware Safety

The ESP32-S3 uses 3.3 V logic. All connected components must be checked for voltage compatibility, appropriate pin assignments and communication interface requirements.

Potential I²C address conflicts should be resolved before integrating multiple sensors.

The wheel magnet and stationary Hall-effect sensor must be securely mounted. Hardware components should be bench-tested before installation on a moving vehicle.

## Author

**Chukwu John Okike**

Computer Science and Technology

Zhejiang University of Technology

Research interests: Embedded Systems, Cybersecurity, Artificial Intelligence, IoT and Software Development.

GitHub: [Chuks400](https://github.com/Chuks400)

## Academic Publication

DriveTrace is archived on Zenodo for academic reference and scholarly citation.

**DOI:** [10.5281/zenodo.24545276](https://doi.org/10.5281/zenodo.24545276)

## Project Vision

DriveTrace explores how affordable embedded hardware, intelligent sensor integration and secure data recording can contribute to more transparent, reliable and accessible vehicle monitoring systems.
