# IoT-Data-Acquisition-Visualization
Connected microcontrollers (STM32, ESP32) to Python backend via MQTT, TCP/IP, or serial communication.  Stored sensor data in databases and visualized using Matplotlib or Dash dashboards.  Implemented alerts for threshold violations or anomalies.  Skills Highlighted: Python, IoT, MQTT, Data Visualization, Embedded Systems

## Engineering context and validation

Validate timestamps, missing samples, calibration and credential handling.

[Engineering portfolio](https://jewel3g.github.io). Production readiness is not independently verified.

## Proposed acquisition and telemetry architecture

Define a versioned sample schema containing device ID, sequence number, UTC timestamp, engineering units and quality flags. Separate transport adapters from ingestion, persistence and visualization. Validate reconnect behavior, duplicate samples, clock drift, missing data and sensor calibration. Measure end-to-end latency and sustained throughput before publishing performance claims.
