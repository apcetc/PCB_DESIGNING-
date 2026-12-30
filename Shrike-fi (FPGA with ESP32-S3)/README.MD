# ShrikeFi Line Follower Carrier PCB
 
A two-layer KiCad carrier board for building a line follower robot (LFR) on the Vicharak **ShrikeFi** (ESP32-S3 + Renesas SLG47910 ForgeFPGA). Jumper wires select which chip senses and which chip drives, so the approaches can be compared on the same hardware.
 
Built as part of the Vicharak Fellowship.
 
> **Status: Rev 1.** Read [Before you power or order](#before-you-power-or-order) first.
 
![3D view](images/pcb_3d.png)
 
## Features
 
- Socket for ShrikeFi with breakout headers for its pins (J6, J5)
- TB6612FNG dual motor driver module
- LM2596S adjustable buck module for the 5 V rail
- 8-channel IR sensor header
- Screw terminals for two motors and the battery
- Battery switch and selectable motor supply (5 V or battery)
 
## Parts
 
| Ref | Part |
|---|---|
| J1 | ShrikeFi board |
| U1 | TB6612FNG module |
| U2 | LM2596S module |
| J13 | 1×10 sensor header |
| J9 / J10 / J11 | Driver inputs / FPGA outputs / ESP32 outputs |
| J12 | Driver power and output breakout |
| J8 | Motor supply select |
| J2, J3, J4 | Screw terminals: motor 1, motor 2, battery |
| SW1 | KNX-100 toggle switch |
 
## Pinout
 
Names are schematic labels. Check them against your board’s silkscreen.
 
**J13 (sensors):** pins 1–8 → `ESP_IO0`–`ESP_IO7`, pin 9 → +5 V, pin 10 → GND.
 
| Pin | J9 (driver in) | J11 (ESP32) | J10 (FPGA) |
|---|---|---|---|
| 1 | AIN2 | ESP_IO34 | FPGA_IO7 |
| 2 | AIN1 | ESP_IO33 | FPGA_IO1 |
| 3 | STBY | ESP_IO29 | FPGA_IO0 |
| 4 | BIN1 | ESP_IO18 | FPGA_IO18 |
| 5 | BIN2 | ESP_IO17 | FPGA_IO17 |
| 6 | PWMA | ESP_IO16 | – |
| 7 | PWMB | ESP_IO15 | – |
 
**J8 (motor supply):** jumper 1–2 = 5 V, jumper 2–3 = battery. No jumper = no motor power.
 
## Configurations
 
| Mode | Sensing | Driving | How |
|---|---|---|---|
| A | ESP32 | ESP32 | J11 → J9, pin for pin |
| B | ESP32 | FPGA | J10 → J9; ESP32 sends commands over the on-board link |
| C | FPGA | ESP32 | J11 → J9; sensors wired to FPGA pins |
| D | FPGA | FPGA | J10 → J9; sensors wired to FPGA pins |
 
**FPGA driving:** only five FPGA pins are on the side header. Tie PWMA and PWMB (J9 pins 6, 7) to 3.3 V (J12 pin 1), apply PWM to AIN1/AIN2 and BIN1/BIN2, and use the fifth pin for STBY.
 
**FPGA sensing (C, D):** eight channels need the ShrikeFi PMOD pins (FPGA GPIO8–15), which may need soldering. This PCB does not route them. Level-shift every signal to 3.3 V.
 
## Before you power or order
 
- [ ] **Outline:** a line resembling an `Edge.Cuts` segment runs inward from the left corner. Run DRC and remove it.
- [ ] **Voltage:** J13 supplies 5 V and ShrikeFi pins are 3.3 V only. Add dividers or buffers on sensor outputs.
- [ ] **Boot pin:** `GPIO0` is a strapping pin. A sensor holding it low at reset enters download mode.
- [ ] **Analog:** ADC1 is GPIO1–10, so at most 7 header pins here can use it. ADC2 (e.g. IO14) conflicts with Wi-Fi.
- [ ] **Labels:** verify `ESP_IO29`; GPIO29 is normally used by flash on the ESP32-S3.
- [ ] **Buck:** set the LM2596S to 5.0 V *before* fitting the ShrikeFi.
- [ ] **Battery:** 13.5 V maximum for the TB6612FNG; no fuse or reverse-polarity protection.
- [ ] **USB:** keep SW1 off while USB is connected until backfeed is ruled out.
 
## Getting started
 
1. Check for shorts with all modules removed.
2. Fit the LM2596S, power J4 and set 5.0 V.
3. Power off, fit the ShrikeFi and driver.
4. Measure sensor output voltage before connecting it.
5. Test motors with the wheels off the ground.
6. Wire mode A and get a working line follower before trying other modes.
 
## Design files
 
### Schematic
![Schematic](images/schematic.png)
 
### Top copper
![Top copper](images/pcb_top.png)
 
### Bottom copper
![Bottom copper](images/pcb_bottom.png)
 
## Roadmap (Rev 1.1)
 
- Level shifting on sensor inputs
- Move the sensor channel off GPIO0
- Route an FPGA sensor header
- Add chassis and motor mounting holes
- Add fuse and reverse-polarity protection
 
## Results
 
Not measured yet. Planned comparison per mode: lap time, line losses, peak deviation and loop period, over at least five runs.
 
