# ESP32-S3 USB Development Board (WIP)

KiCad hardware design for an ESP32-S3-WROOM-1 based development board. The current schematic includes a USB-C 2.0 connector, CH340C USB-to-serial interface, AMS1117-3.3 regulator, reset/program buttons, LEDs, and expansion headers.

## Design files

- `esp32-s3.kicad_pro` - KiCad project settings
- `esp32-s3.kicad_sch` - schematic
- `esp32-s3.kicad_pcb` - PCB layout

Open the project in KiCad 10 or later. The PCB layout includes routing, but electrical-rule and design-rule checks have not been run as part of this publication. Treat this as a work in progress: review the schematic, verify footprints and clearances, and test a prototype before fabrication or use.

No firmware, assembled-board evidence, or validated bill of materials is included yet.