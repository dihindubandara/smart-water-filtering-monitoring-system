# Dashboard and local display

[Project overview](../README.md) · [System architecture](system-architecture.md)

The prototype presented information at two locations. Someone standing beside the unit could check the TFT LCD, while a remote user could review the web dashboard backed by Supabase.

| Information | TFT LCD | Web dashboard |
| --- | --- | --- |
| Live sensor readings | Shown | Shown |
| Maintenance alerts | Shown | Shown |
| 30-day water usage history | Not documented | Available |

## Interpreting the 30-day view

The history feature covered water usage. The project description does not establish whether the dashboard preserved every individual sensor reading for the same period. A 30-day view also leaves open how long the database retained the underlying records.

## Implementation scope

The original interface, database schema and data transfer code are unavailable in this edition. The recorded features do not establish a particular Supabase service, database table design, refresh interval or method for aggregating flow readings.
