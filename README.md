# micro:bit boards (mbit)

Simple project boards for the BBC micro:bit V2, the micro:bit version of the richa ESP32-C3 boards.

## Common base (every board)

- micro:bit V2 bolted on its 5 rings (M3 + 10 mm standoffs): P0 free for one direct signal, P1 = SDA, P2 = SCL, 3V, GND.
- XL9535 I2C I/O expander (0x20) under the micro:bit: 16 extra pins. P00-P15 for the features, P16 = red LED, P17 = green LED.
- Power: USB-C -> TP4056 charger (500 mA) -> 1S Li-ion (JST PH) -> ON/OFF switch -> VCC -> AP2112K-3.3 -> 3V3 (micro:bit 3V ring + I2C parts).
- Debug OLED socket (GND VCC SCL SDA) on the I2C bus, 4k7 pull-ups on SDA / SCL.
- Tabs on the left and right edges (6 mm, 2.2 mm hole) like richa 37 v3.
- Schematic drawn in titled blocks with wires; ERC and DRC (errors) with schematic parity.

Use a protected 1S cell (the TP4056 has no protection). Do not power the micro:bit from its own USB and the battery at the same time.

## IP5306 versions (58-64)

Boards 58-64 are copies of 01 and 03-08 with the TP4056 replaced by an IP5306_I2C (LCSC C488349, SOIC-8 EP, I2C 0x75 on the same bus):
- USB-C VBUS -> VIN (10uF); 1S cell on BAT (10uF); 1uH FNR5040S from SW to BAT; VOUT = 5 V (2 x 22uF) -> ON/OFF switch -> VCC (5 V) -> AP2112K-3.3.
- The switch is after VOUT, so the cell still charges when the board is off. KEY button (PTS810) to GND turns the boost on / off.
- Firmware: write reg 0x00 bit 1 = 1 (KEY/boost keep-on) at start-up, or the IP5306 turns the 5 V off at light load.

## Boards

| Board | What it does | ERC | DRC | Unconnected | Parity | Size (mm) |
|---|---|---|---|---|---|---|
| [01_mbit_keys](01_mbit_keys/v1) | Keys: 4 push buttons on XL9535 P00-P03 (10k pull-ups, pressed = 0). | 0 | 0 | 0 | 0 | 72 x 79 |
| [02_mbit_relay](02_mbit_relay/v1) | Relays: 2 x SRD-03VDC (3 V coil on 3V3, about 120 mA each) driven by S8050 from XL9535 P00 / P01, 10k pull-down (off at boot), 1N4148W flyback. Contacts NC COM NO on screw terminals. | 0 | 0 | 0 | 0 | 72 x 105 |
| [03_mbit_motor](03_mbit_motor/v1) | Motors: PCA9685 (0x40) gives 4 PWM to 2 x L9110S (speed + direction), motors on VCC (battery). | 0 | 0 | 0 | 0 | 72 x 82 |
| [04_mbit_servo](04_mbit_servo/v1) | Servos: 4 servo headers on PCA9685 (0x40) channels 0-3, servo power = VCC (battery), 470uF. | 0 | 0 | 0 | 0 | 72 x 79 |
| [05_mbit_sonar](05_mbit_sonar/v1) | Servo + sonar: HC-SR04P / RCWL-1601 (3.3 V sonar) TRIG on P00, ECHO on P0 (pulse timing). Servo on PCA9685 channel 0. | 0 | 0 | 0 | 0 | 72 x 85 |
| [06_mbit_eyes](06_mbit_eyes/v1) | OLED eyes: 2 x 0.96in OLED on the I2C bus. Set the right eye to 0x3D (address jumper on the module), the left stays 0x3C. | 0 | 0 | 0 | 0 | 72 x 75 |
| [07_mbit_vlx](07_mbit_vlx/v1) | VL53L0X: laser distance (0x29) on the I2C bus, XSHUT on P00, GPIO1 on P01. | 0 | 0 | 0 | 0 | 72 x 75 |
| [08_mbit_pot](08_mbit_pot/v1) | Potentiometer: RK09K 10k, wiper on P0 (analog read 0-1023). | 0 | 0 | 0 | 0 | 72 x 85 |
| [09_mbit_joystick](09_mbit_joystick/v1) | Joystick: X/Y on an ADS1115 ADC (0x48, A0/A1) because the rings give one analog pin; button on P00 (10k pull-up). Module powered from 3V3. | 0 | 0 | 0 | 0 | 72 x 75 |
| [10_mbit_buzzer](10_mbit_buzzer/v1) | Buzzer: passive 12 mm buzzer on VCC driven by S8050 from P0 (music.play on pin0), 1N4148W across. | 0 | 0 | 0 | 0 | 72 x 84 |
| [11_mbit_neopixel](11_mbit_neopixel/v1) | NeoPixels: 8 x WS2812B on VCC, data from P0 through 330R (neopixel.NeoPixel(pin0, 8)). | 0 | 0 | 0 | 0 | 72 x 84 |
| [12_mbit_light](12_mbit_light/v1) | Light: 2 LDR dividers (10k) on an ADS1115 ADC (0x48, A0 = left, A1 = right) for a light-following robot. | 0 | 0 | 0 | 0 | 72 x 76 |
| [13_mbit_line](13_mbit_line/v1) | Line follower: 5-channel TCRT5000 module, digital outputs on XL9535 P00-P04, powered from 3V3. | 0 | 0 | 0 | 0 | 72 x 75 |
| [14_mbit_imu](14_mbit_imu/v1) | IMU: MPU6050 (GY-521) on the I2C bus at 0x68 (AD0 = GND), INT on P00. | 0 | 0 | 0 | 0 | 72 x 75 |
| [15_mbit_env](15_mbit_env/v1) | Environment: BME280 (temperature, humidity, pressure, 0x76) and BH1750 light (0x23) on the I2C bus. | 0 | 0 | 0 | 0 | 72 x 75 |
| [16_mbit_sound](16_mbit_sound/v1) | Sound: MAX4466 electret microphone module, analog output on P0. | 0 | 0 | 0 | 0 | 72 x 75 |
| [17_mbit_colour](17_mbit_colour/v1) | Colour sensor: TCS34725 on the I2C bus (0x29), white LED on P00, INT on P01. | 0 | 0 | 0 | 0 | 72 x 75 |
| [18_mbit_audio](18_mbit_audio/v1) | Audio: PAM8302 2.5 W amplifier module on VCC, input = P0 sound through a 1k / 10nF filter, SD (on/off) on P00. Speaker on the module terminal. | 0 | 0 | 0 | 0 | 72 x 75 |
| [19_mbit_encoder](19_mbit_encoder/v1) | Rotary encoder: EC11 with push button, A P00, B P01, button P02, 10k pull-ups. | 0 | 0 | 0 | 0 | 72 x 86 |
| [20_mbit_touch](20_mbit_touch/v1) | Touch: 4 TTP223 touch modules, outputs on XL9535 P00-P03. | 0 | 0 | 0 | 0 | 72 x 75 |
| [21_mbit_ir](21_mbit_ir/v1) | IR: VS1838B 38 kHz receiver on P0 (remote control codes). | 0 | 0 | 0 | 0 | 72 x 75 |
| [22_mbit_stepper](22_mbit_stepper/v1) | Steppers: 2 ULN2003 driver boards on cables (28BYJ-48), A = P00-P03, B = P04-P07, driver power = VCC. | 0 | 0 | 0 | 0 | 72 x 75 |
| [23_mbit_power](23_mbit_power/v1) | Power monitor: INA219 (0x40) measures the current from VCC to the LOAD terminal and the battery voltage. | 0 | 0 | 0 | 0 | 72 x 79 |
| [24_mbit_grove](24_mbit_grove/v1) | Grove I2C hub: 4 sockets (SCL SDA VCC GND) on the I2C bus, 3V3. | 0 | 0 | 0 | 0 | 72 x 77 |
| [25_mbit_gps](25_mbit_gps/v1) | GPS: module TX -> P0 (uart.init(9600, rx=pin0)), RX not used. | 0 | 0 | 0 | 0 | 72 x 75 |
| [26_mbit_servo16](26_mbit_servo16/v1) | Servos: PCA9685 16-channel module on the I2C bus (0x40). Servo power V+ from its own 5-6 V screw terminal. | 0 | 0 | 0 | 0 | 72 x 82 |
| [27_mbit_keypad](27_mbit_keypad/v1) | Keypad: 4x4 membrane keypad, rows P00-P03 (outputs), columns P04-P07 (inputs, 10k pull-ups). | 0 | 0 | 0 | 0 | 72 x 75 |
| [28_mbit_matrix](28_mbit_matrix/v1) | LED matrix: WS2812 8x8 matrix or ring on a 3-pin header, data from P0 through 330R, 470uF on VCC. | 0 | 0 | 0 | 0 | 72 x 78 |
| [29_mbit_score](29_mbit_score/v1) | Score display: HT16K33 4-digit 7-segment backpack on the I2C bus (0x70). | 0 | 0 | 0 | 0 | 72 x 75 |
| [30_mbit_lcd](30_mbit_lcd/v1) | LCD: 16x2 LCD with PCF8574 I2C backpack (0x27) on 3V3 (use a 3.3 V LCD, or turn the contrast pot). | 0 | 0 | 0 | 0 | 72 x 75 |
| [31_mbit_gesture](31_mbit_gesture/v1) | Gesture: APDS-9960 on the I2C bus (0x39), INT on P00. | 0 | 0 | 0 | 0 | 72 x 75 |
| [32_mbit_rfid](32_mbit_rfid/v1) | RFID: PN532 module in I2C mode (0x24, set its switches), IRQ P00, reset P01. | 0 | 0 | 0 | 0 | 72 x 75 |
| [33_mbit_weight](33_mbit_weight/v1) | Weight: HX711 load-cell amplifier, SCK on P0 (short clock pulses), DT on P00. | 0 | 0 | 0 | 0 | 72 x 75 |
| [34_mbit_heart](34_mbit_heart/v1) | Heart rate: MAX30102 on the I2C bus (0x57), INT on P00. | 0 | 0 | 0 | 0 | 72 x 75 |
| [35_mbit_gas](35_mbit_gas/v1) | Gas: MQ-2 / MQ-135 module on VCC, AO through a 10k / 20k divider to P0. The heater wants 5 V: on the battery it reads low, calibrate. | 0 | 0 | 0 | 0 | 72 x 75 |
| [36_mbit_magnet](36_mbit_magnet/v1) | Magnet: A3144 hall switch on P00 and a reed switch header on P01, 10k pull-ups. | 0 | 0 | 0 | 0 | 72 x 76 |
| [37_mbit_mosfet](37_mbit_mosfet/v1) | Power switches: 2 x AO3400 low-side MOSFET on P00 / P01 (100k pull-down, off at boot), SS14 flyback, load between VCC (+) and OUT (-). | 0 | 0 | 0 | 0 | 72 x 99 |
| [38_mbit_garden](38_mbit_garden/v1) | Garden: soil probe powered from P00 only while reading (less corrosion), analog on P0. Pump on an AO3400 from P01, SS14 flyback. | 0 | 0 | 0 | 0 | 72 x 84 |
| [39_mbit_haptic](39_mbit_haptic/v1) | Haptic: coin vibration motor on an AO3400 from P00 (100k pull-down), 1N4148W flyback. | 0 | 0 | 0 | 0 | 72 x 75 |
| [40_mbit_logger](40_mbit_logger/v1) | Logger: OpenLog serial microSD logger, RXI <- P0 (uart.init(9600, tx=pin0)). | 0 | 0 | 0 | 0 | 72 x 75 |
| [41_mbit_wheels](41_mbit_wheels/v1) | Wheel encoders: left A/B P00/P01, right A/B P02/P03 (read the XL9535 often; for slow wheels). | 0 | 0 | 0 | 0 | 72 x 75 |
| [42_mbit_cservo](42_mbit_cservo/v1) | Continuous servos: 2 x 360 deg servo headers on PCA9685 (0x40) channels 0-1 as wheel drives; servo power V+ from its own 5-6 V screw terminal, 470uF. | 0 | 0 | 0 | 0 | 72 x 92 |
| [43_mbit_pantilt](43_mbit_pantilt/v1) | Pan tilt: pan servo on PCA9685 (0x40) channel 0, tilt on channel 1, servo power = VCC (battery), 470uF. | 0 | 0 | 0 | 0 | 72 x 79 |
| [44_mbit_gripper](44_mbit_gripper/v1) | Gripper: servo on PCA9685 (0x40) channel 0; open / closed microswitches on JST-PH plugs, P00 / P01 (10k pull-ups, pressed = 0). | 0 | 0 | 0 | 0 | 72 x 90 |
| [45_mbit_bumpers](45_mbit_bumpers/v1) | Bumpers: 4 bumper microswitches on JST-PH plugs at the corners, P00-P03 (10k pull-ups). XL9535 INT -> P0 (10k pull-up): a hit wakes the micro:bit without polling. | 0 | 0 | 0 | 0 | 72 x 73 |
| [46_mbit_tofarray](46_mbit_tofarray/v1) | ToF array: 3 x VL53L0X (front / left / right), XSHUT on P00 / P01 / P02: wake them one by one and give each its own address (0x30, 0x31, 0x32). | 0 | 0 | 0 | 0 | 72 x 75 |
| [47_mbit_cliff](47_mbit_cliff/v1) | Cliff sensors: 3 TCRT5000 IR modules looking down, digital outputs on P00 / P01 / P02 (set the threshold with the module trimmer). | 0 | 0 | 0 | 0 | 72 x 75 |
| [48_mbit_thermal](48_mbit_thermal/v1) | Thermal camera: AMG8833 8x8 IR array on the I2C bus (0x69), INT on P00. | 0 | 0 | 0 | 0 | 72 x 75 |
| [49_mbit_compass](49_mbit_compass/v1) | Compass: QMC5883L (GY-271) magnetometer on the I2C bus (0x0D), DRDY on P00. Mount it away from motors. | 0 | 0 | 0 | 0 | 72 x 75 |
| [50_mbit_rain](50_mbit_rain/v1) | Rain + water level: rain board AO and water-level probe S on an ADS1115 ADC (0x48, A0 / A1); rain DO on P00. | 0 | 0 | 0 | 0 | 72 x 86 |
| [51_mbit_air](51_mbit_air/v1) | Air quality: SGP30 (0x58) or ENS160 (0x53) module on the I2C bus (same 4-pin order VIN GND SCL SDA - check your module). | 0 | 0 | 0 | 0 | 72 x 75 |
| [52_mbit_lidar](52_mbit_lidar/v1) | Lidar: VL53L1X long-range time-of-flight (up to 4 m, 0x29) on the I2C bus, XSHUT on P00, GPIO1 on P01. | 0 | 0 | 0 | 0 | 72 x 75 |
| [53_mbit_buttons](53_mbit_buttons/v1) | Arcade buttons: 4 plugs (JST-XH) for 24 / 30 mm arcade buttons, P00-P03 (10k pull-ups, pressed = 0). | 0 | 0 | 0 | 0 | 72 x 78 |
| [54_mbit_slider](54_mbit_slider/v1) | Slide potentiometer: Bourns PTA6043 (60 mm travel) 10k, wiper on P0 (analog read 0-1023). Board is 84 mm wide to fit it. | 0 | 0 | 0 | 0 | 84 x 86 |
| [55_mbit_solar](55_mbit_solar/v1) | Solar: 6 V panel terminal -> INA219 (0x40, panel current + voltage) -> CN3791 MPPT charger module -> the 1S cell (in parallel with the USB-C TP4056: both stop at 4.2 V). | 0 | 0 | 0 | 0 | 72 x 88 |
| [56_mbit_rtc](56_mbit_rtc/v1) | RTC: DS3231SN (0x68) on the I2C bus with a CR2032 backup cell, INT/SQW on P00 (10k pull-up) for alarms. Unused pins 5-12 to GND as the datasheet asks. | 0 | 0 | 0 | 0 | 72 x 105 |
| [57_mbit_display](57_mbit_display/v1) | Display: 1.3in SH1106 128x64 I2C OLED (0x3C) as the main display. The debug OLED socket stays separate: set one of them to 0x3D. | 0 | 0 | 0 | 0 | 72 x 75 |
| [58_mbit_keys_i2c](58_mbit_keys_i2c/v1) | Keys: 4 push buttons on XL9535 P00-P03 (10k pull-ups, pressed = 0). Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 84 |
| [59_mbit_motor_i2c](59_mbit_motor_i2c/v1) | Motors: PCA9685 (0x40) gives 4 PWM to 2 x L9110S (speed + direction), motors on VCC (5 V boost). Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 88 |
| [60_mbit_servo_i2c](60_mbit_servo_i2c/v1) | Servos: 4 servo headers on PCA9685 (0x40) channels 0-3, servo power = VCC (5 V boost), 470uF. Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 85 |
| [61_mbit_sonar_i2c](61_mbit_sonar_i2c/v1) | Servo + sonar: HC-SR04P / RCWL-1601 (3.3 V sonar) TRIG on P00, ECHO on P0 (pulse timing). Servo on PCA9685 channel 0. Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 90 |
| [62_mbit_eyes_i2c](62_mbit_eyes_i2c/v1) | OLED eyes: 2 x 0.96in OLED on the I2C bus. Set the right eye to 0x3D (address jumper on the module), the left stays 0x3C. Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 81 |
| [63_mbit_vlx_i2c](63_mbit_vlx_i2c/v1) | VL53L0X: laser distance (0x29) on the I2C bus, XSHUT on P00, GPIO1 on P01. Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 81 |
| [64_mbit_pot_i2c](64_mbit_pot_i2c/v1) | Potentiometer: RK09K 10k, wiper on P0 (analog read 0-1023). Power: IP5306_I2C (0x75) charges the 1S cell from USB-C and boosts it to 5 V (VCC, after the ON/OFF switch, so it still charges when off); KEY button = boost on/off. Firmware: write reg 0x00 bit 1 = 1 to keep the 5 V boost on at light load. | 0 | 0 | 0 | 0 | 72 x 90 |

![boards](boards_overview_2026-12-23.png)

Each board folder: `v1/<board>.kicad_pro / .kicad_sch / .kicad_pcb`, `schematic.pdf`, `render_top.png`, ERC / DRC reports.
The micro:bit footprint and 3D model are shared in `kicad_parts/`.
