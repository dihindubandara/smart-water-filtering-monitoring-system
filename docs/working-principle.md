# Working principle

[Project overview](../README.md) · [Filtration process](filtration-process.md) · [Dashboard](dashboard.md)

## Monitoring

The Arduino Nano and ESP8266 collected and processed readings from the water-quality and flow sensors. The system made current measurements and maintenance alerts available at the unit and on the web dashboard.

## Automatic actions

| Operating condition | Reported response | Unconfirmed detail |
| --- | --- | --- |
| Water selected for another treatment pass | Automatic re-filtration | Which inputs triggered the decision and when the cycle ended |
| Low tank level | Automatic refilling | Level detection method and refill stop condition |
| Maintenance condition | Alert on the local and web interfaces | Trigger criteria and acknowledgement behaviour |

## Reading the system behaviour

A low tank and a request for another filtration pass represent separate control decisions. The first concerns the amount of water available. The second concerns repeating treatment. The project summary does not specify which decision took priority if both occurred together.

The distinction also matters when interpreting alerts. A displayed measurement alone cannot identify the exact control rule that ran at that moment. Recovering those rules requires the original firmware or design notes.
