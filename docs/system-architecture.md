# System architecture

[Project overview](../README.md) · [Hardware](hardware.md) · [Working principle](working-principle.md)

The system had two main jobs. It managed the filtration unit and made the unit’s operating information visible to users. The diagram separates those responsibilities without assigning individual tasks to either board.

```mermaid
flowchart TD
    Q["Water quality sensors"] --> E["Embedded system"]
    F["Flow sensor"] --> E
    E --> P["Process control"]
    P --> R["Re-filtration"]
    P --> T["Low-tank refill"]
    E --> D["Readings and maintenance alerts"]
    D --> L["TFT LCD at the unit"]
    D --> B["Supabase-backed web dashboard"]
```

## Interfaces

| Boundary | Information or action | Implementation detail still unknown |
| --- | --- | --- |
| Sensors to embedded system | Turbidity, pH, conductivity/TDS and flow readings | Signal conditioning, pins and sampling intervals |
| Arduino Nano and ESP8266 | Data acquisition and processing across the two boards | Task allocation and inter-board protocol |
| Controller to treatment unit | Re-filtration and refill actions | Actuators, drivers and plumbing routes |
| Embedded system to displays | Measurements and maintenance alerts | Payload format, refresh rate and offline behaviour |

The diagram groups both boards into one embedded system. It does not establish whether a network connection was required for automatic control or how the controller responded to a loss of connectivity.
