# The Nerve Engineering Log

This log records the project's hardware and firmware design decisions.

### Feb 1 — System concept

The initial design combined a Hall Effect joystick for analog input, a display for status, a rotary encoder for adjustable values, and physical switches for control actions.

### Feb 3 — Schematic and power

The schematic was started in EasyEDA. A custom footprint was created for the KF128 terminal, and the power path was organized around an LDO for the main logic and display.

![Schematic](assets/diagrams/Schematic.png)

### Feb 7 — Save/panic control

A physical save/panic input was added to the design for triggering a snapshot or other user-defined emergency action.

![Panic Button Concept](assets/journal/Panic.png)

### Feb 11–13 — Display, controller, and modular connectors

The display interface changed from I2C to SPI to support faster updates. The controller selection moved to the ESP32-S3 ProS3 for native USB HID support, wireless connectivity, and integrated LiPo charging. External controls were moved to JST connectors and KF128 terminals so they can be replaced without modifying the PCB.

![ESP32-S3 ProS3](assets/journal/ProS3.jpg)

### Feb 14–15 — PCB routing

Routing work focused on keeping SPI lines away from analog joystick traces, using short paths and ground guard traces, and completing the second layer, vias, ground pours, and design-rule checks.

![PCB Routing](assets/journal/Trilhas.png)
![PCB Design](assets/journal/PCB_Branca.png)

### Feb 18–20 — Enclosure

The enclosure was developed around the PCB STEP model, with an approximately 15-degree tilt and rear ventilation slots for airflow.

![Back Ventilation Slots](assets/journal/BackView.png)

### Feb 27 — Firmware

The MicroPython firmware was organized in `main.py` to handle the joystick, encoder, display, panic input, and switch actions. The intended output supports USB HID and serial or Wi-Fi webhook integrations.

### Feb–Mar — Integration and documentation

The PCB, enclosure, external controls, wiring, and bill of materials were cross-checked as the design changed. Component choices and the Version A configuration are documented in the [BOM](the_nerve_bom.csv) and [budget](BLUEPRINT_BUDGET.md).

### May — Final design pass

The PCB layer label was corrected to identify the bottom layer, and the enclosure renders were updated to show the assembled control layout.

![PCB Bottom Layout](assets/journal/PCB_Layout_Bottom.png)
![Enclosure Hero Render](assets/renders/tinkercad_top_view.png)
![Enclosure Back View](assets/renders/tinkercad_back_view.png)
