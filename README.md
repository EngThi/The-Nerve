# The Nerve Automation Motherboard

![The Nerve Hero Render](assets/renders/tinkercad_top_view.png)

The Nerve is a modular controller for automation workflows and video pipelines. It uses an ESP32-S3 for native Wi-Fi, Bluetooth, and USB HID support.

[Hardware](#hardware-design) | [Build Log](JOURNAL.md) | [Budget](BLUEPRINT_BUDGET.md) | [Production Files](hardware/production/)

## Hardware Design

The PCB was designed in EasyEDA and the enclosure in CAD. Source design and manufacturing files are included in this repository.

![Enclosure Back View](assets/renders/tinkercad_back_view.png)

![PCB Bottom Layout](assets/journal/PCB_Layout_Bottom.png)
![PCB Render](assets/renders/Board.png)

### Hardware

| Part | Description | Price |
| :--- | :--- | ---: |
| ESP32-S3-DevKit-LiPo | Native USB HID and built-in LiPo charging | $8.70 |
| Custom PCB (5pcs) | 2-layer PCB fabrication | $4.00 |
| Toggle Switch Missile Cover | Safety arming switch | $3.73 |
| Outemu MX Switches (5pcs) | Mechanical switches | $2.12 |
| K-Silver JH16 Hall Joystick (2x) | Hall Effect analog stick | $8.12 |
| EC11 Rotary Encoder (10pcs) | Rotary input | $2.58 |
| JST-PH 2.0mm 2P Connector | Battery connection | $1.31 |
| Round TFT GC9A01 Display | 1.28 inch SPI display | $1.38 |
| LiPo 1800mAh 3.7V Battery | Standalone power source | $5.05 |
| SMD Components Batch | LCSC capacitors, resistors, and ICs | $14.38 |

Full component details are in the [BOM](the_nerve_bom.csv); the [hardware budget](BLUEPRINT_BUDGET.md) includes delivery-cost estimates.

## Firmware and Operation

The board operates as a standalone trigger or as a controller connected to a computer or server. It can send serial JSON data or trigger webhooks for workflows such as n8n automation and video processing.

1. Connect the joystick to the ADC1 pins (pins 1 and 2), the rotary encoder to the quadrature decoder pins (pins 15 and 16), and the switches to their corresponding JST ports, using the [wiring diagram](assets/diagrams/EXTERNAL_WIRING_GUIDE.png).
2. Install MicroPython on the ESP32 and upload [`firmware/main.py`](firmware/main.py).
3. Power the board over USB-C or with a compatible 1800mAh LiPo battery.

The safety switch arms the controller, the encoder adjusts the intensity value, the joystick provides X/Y input, and the mechanical switch executes the selected action. When armed, the firmware sends the control values as JSON over serial; Wi-Fi webhook integration can be added to the firmware.

Import the workflows in [`automation/n8n/flows/`](automation/n8n/flows/) into n8n. `trigger_executor.json` receives a webhook; `video_pipeline.json` processes the received intensity and joystick parameters.

## Schematics

![Schematic Diagram](assets/diagrams/Schematic.png)

## Build and Budget

The estimated delivered cost for Version A is **$99.77**. See [BLUEPRINT_BUDGET.md](BLUEPRINT_BUDGET.md) for the itemized budget.
