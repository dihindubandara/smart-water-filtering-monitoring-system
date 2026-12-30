# Smart Water Filtering & Monitoring System

**Completed team project · January–February 2026**  
General Sir John Kotelawala Defence University · Sri Lanka

Our team built a prototype that combined automated water filtration with live monitoring. A local TFT LCD showed readings and maintenance alerts at the unit. A Supabase-backed web dashboard let users check the system remotely and review 30 days of water usage.

## System at a glance

```mermaid
flowchart TD
    S["Turbidity, pH, conductivity/TDS and flow"] --> C["Arduino Nano and ESP8266"]
    C --> A["Automatic re-filtration and tank refilling"]
    C --> L["Local TFT LCD"]
    C --> W["Web dashboard with Supabase"]
    W --> H["30-day usage history"]
```

The arrows show functions and information flow. See the [system architecture](docs/system-architecture.md) for the distinction between sensing, control and reporting.

## What the prototype did

- **Monitored water conditions** using turbidity, pH and conductivity/TDS sensors. A flow sensor tracked water movement.
- **Automated treatment** using activated charcoal, ceramic chips and UV treatment, with automatic re-filtration and low-tank refilling.
- **Reported current and historical information** through local and web interfaces, including maintenance alerts.

> **Scope**  
> This repository documents the completed prototype. The original firmware and dashboard source are not included in this edition. The project record contains no independent water-quality validation or evidence that the treated water met drinking-water standards.

## Explore the project

| Guide | What it covers |
| --- | --- |
| [System architecture](docs/system-architecture.md) | How the subsystems fit together |
| [Hardware](docs/hardware.md) | Boards, sensors and display |
| [Working principle](docs/working-principle.md) | How monitoring and automatic actions differ |
| [Filtration process](docs/filtration-process.md) | Treatment components and re-filtration |
| [Dashboard](docs/dashboard.md) | Live readings, maintenance alerts and usage history |

## Credits

Dihindu Bandara and teammates at General Sir John Kotelawala Defence University developed this project. This overview draws on Dihindu’s project description. The diagrams illustrate the design at a functional level.
