# GreenMobi headunit

The GreenMobi headunit is a steering-wheel display and communications unit for the [GreenMobi electric kart](https://github.com/G-Pereira/go-kart). A custom KiCad carrier mates with an Orange Pi CM5 through three Hirose DF40 connectors and drives a 7-inch TOP070FHD03HB touchscreen. Android is the target operating system.

![Headunit architecture showing the Orange Pi CM5, display, power, CAN, GNSS, and wireless links](docs/headunit-architecture.svg)

[Editable draw.io diagram](docs/headunit-architecture.drawio)

## Interfaces

| Function | Design |
| --- | --- |
| Display and power | Four-lane MIPI DSI1. The kart converts traction-battery power to regulated 24 V DC, which feeds the 5 V CM5 supply, switched 1.8 V panel logic, ±5.5 V bias, and LED backlight. The CM5 controls the display power sequence and resets. |
| Drivetrain | CAN link between the CM5 carrier and the chassis VESC. |
| Positioning | Quectel LG290P RTK GNSS over UART, with a chassis-mounted GNSS antenna. |
| Wireless | AMPAK AP6256 over SDIO and Bluetooth HCI UART with RTS/CTS. A shared external 2.4 GHz antenna serves the pit Wi-Fi link and driver headset. |

## Repository and status

- [KiCad project](hardware/greenmobi-headunit.kicad_pro) includes the power and display schematics, DSI connections, CM5 connector placement, and LCSC part fields.
- [Software](software/) contains a ChibiOS LED-blink bring-up example. The CM5 Android software, touch interface, CAN, GNSS, and radio integration are planned. PCB routing and electrical bring-up are pending.
