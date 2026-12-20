# Wiring

Tested: microphone, amplifier, speaker, one LED and both touch buttons. Not yet tested: the full LED chain.

## Parts

| Part | Notes |
|------|-------|
| ESP32 Dev Kit C (AZ-Delivery), ESP32-WROOM-32, 38 pins, CP2102, micro USB | 4 MB flash, no PSRAM |
| Perfboard, 4 x 6 cm | carries the ESP32 and slides into the base of the enclosure; often part of hobby assortment boxes, for example on Amazon |
| 4 self-tapping countersunk screws, M3 x 6 mm | fasten the cover to the base of the enclosure |
| INMP441 | I2S microphone |
| MAX98357A | I2S amplifier. Amplifier modules with an analog input do not work. |
| Speaker, 4 ohm, 3 W | |
| 8x WS2812B single LED boards | one chain: 7 in a row (front), then 1 on top (logo) |
| 2x TTP223 touch module | mute and custom button, momentary mode (solder pads A and B open) |
| 100 kOhm resistor | MAX98357A GAIN to GND (15 dB) |
| USB-C panel socket with two wires | snaps into the back of the enclosure, power only, about 15 x 9 mm |

## Connections

![Wiring diagram](wiring.svg)

The board prints `G32` for GPIO32, and `V5` for the 5 V pin. All grounds are
connected together. Do not use `CMD`, `SD0`-`SD3` or `CLK`: they belong to the
flash memory.

Other ESP32 boards arrange their pins differently. Go by the labels, not by the
position.

| Module pin | ESP32 pin |
|------------|-----------|
| INMP441 VDD | 3V3 |
| INMP441 GND | GND |
| INMP441 L/R | GND (left channel) |
| INMP441 WS | GPIO26 |
| INMP441 SCK | GPIO25 |
| INMP441 SD | GPIO33 |
| MAX98357A VIN | V5 (5 V) |
| MAX98357A GND | GND |
| MAX98357A LRC | GPIO26 |
| MAX98357A BCLK | GPIO25 |
| MAX98357A DIN | GPIO27 |
| USB-C socket red (+) | V5 (5 V) |
| USB-C socket black (-) | GND |
| First LED 5V | V5 (5 V) |
| First LED GND | GND |
| First LED DIN | GPIO32 |
| Touch "mute" VCC / GND / I/O | 3V3 / GND / GPIO18 |
| Touch "custom" VCC / GND / I/O | 3V3 / GND / GPIO19 |

The speaker connects to the two output terminals of the MAX98357A, not to GND.

## LED chain

```
GPIO32 -> DIN [LED 1] DOUT -> ... -> [LED 7] DOUT -> DIN [LED 8]
              front bar, LED 1-7                      top logo
```

Every LED also needs 5 V and GND.

The configuration is set to one LED (`led_count: "1"`). For the full chain, set
it to `"8"`; all LEDs then show the same status colour. The front bar
(index 0-6) and the logo (index 7) cannot be controlled separately.

## Power

Use a USB supply with at least 2 A.

In the enclosure the device is powered through the USB-C socket, which carries
no data. To flash over USB, open the enclosure and use the micro USB port of the
ESP32 board. Unplug the USB-C socket first.

Two-wire USB-C sockets often lack the resistors that a USB-C charger needs to
detect a device. If the board stays off with a USB-C to USB-C cable, use a
USB-A to USB-C cable.
