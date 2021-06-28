# GPIO-Belegung

Nach BCM-Schema (nach GPIO-Nummern), nicht nach Pin-Nummern.

[![Raspberry Pi Pinout](https://raw.githubusercontent.com/Gadgetoid/Pinout.xyz/master/resources/raspberry-pi-pinout.png)](https://pinout.xyz/)

[Raspberry Pi 4 official Data Sheet](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/rpi_DATA_2711_1p0_preliminary.pdf)

| GPIO # | Verwendung                         | Als env var konfigurierbar |
|--------|------------------------------------|----------------------------|
| 14     | Drehschalter (BUTTON_PIN)          | Ja                         |
| 15     | Drehschalter (PIN_DT)              | Ja                         |
| 16     | Drehschalter (PIN_CLK)             | Ja                         |
| 18     | Bewegungssensor (PIR)              | Nein                       |
| 22     | Lichtschranke (SIG)                | Nein                       |
| 23     | LED (LED_GRUEN)                    | Nein                       |
| 24     | LED (LED_ROT)                      | Nein                       |
| 25     | Buzzer / Lautsprecher (BUZZER_PIN) | Nein                       |

Zur Stromversorgung der Sensoren / Aktoren werden derzeit die Pin-Nummern Pin 1 (3V3) und Pin 6 (GND) verwendet.