# Hardware

[Project overview](../README.md) · [System architecture](system-architecture.md)

## Electronics

| Component | Role in the prototype |
| --- | --- |
| Arduino Nano and ESP8266 | Acquired and processed sensor data as part of the embedded system |
| Turbidity sensor | Monitored water cloudiness |
| pH sensor | Monitored acidity or alkalinity |
| Conductivity/TDS sensing | Reported conductivity or a related total dissolved solids reading |
| Flow sensor | Monitored water passing through the system |
| TFT LCD | Displayed live information and maintenance alerts at the unit |

The project description groups conductivity and total dissolved solids (TDS) together. It does not specify two separate probes or a conversion factor. The low-tank refill feature is documented, but the method used to detect the tank level is unspecified.

## What a wiring diagram would need

A reproducible wiring diagram requires the exact board revisions, sensor modules, pin assignments, power supplies and actuator connections. These details cannot be inferred from the board names alone. This inventory covers the identified components and omits speculative part numbers.

For the treatment components, see [Filtration process](filtration-process.md).
