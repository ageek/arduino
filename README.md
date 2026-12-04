# arduino

About 70 working sketches from my microcontroller tinkering, 2017 to 2019: clocks, displays and
sensors on cheap boards. Every folder ending in `-OK` was tested on real hardware and works.

## Boards

- **ATtiny85 and Digispark** (and one ATtiny13): the most sketches; small clocks and watches
- **Arduino Uno R3**: displays, sensors, and a high-voltage programmer for ATtinys
- **Arduino Pro Mini**
- **NodeMCU (ESP8266)**: Wi-Fi scan, I2C LCD

## Parts used

| Kind | Parts |
|------|-------|
| Real-time clocks | DS3231, DS1307, DS1302 |
| Displays | SSD1306 OLED (128x64, 128x32), Nokia 5110, TM1637 7-segment, MAX7219 LED matrix, ST7735 TFT, 16x2 I2C LCD |
| Sensors | DHT11, DS18B20, GP2Y10 dust sensor, HC-SR501 motion (PIR), NEO-6M GPS, ATtiny internal temperature |

## Favourites

- [Digital watch on an ATtiny85: DS3231 clock and 128x64 OLED](Digispark-and-ATTiny85-DS3231-1306-128x64-OLED-Digital-watch-OK)
- [High-voltage programmer on an Uno to reset ATtiny85 fuses](UnoR3-HighVoltageProgrammer-for-Attinys-OK)
- [Dust sensor (GP2Y10) on an Uno with Ethernet](UnoR3-GP2Y10-DustSensor-Eth--OK)
- [Motion sensor switching a relay](UnoR3-HCSR501-5vLowRelay-OK)
- [Pac-Man on a MAX7219 LED matrix](UnoR3-MD_MAX72xx_Pacman-example-ok)
- [Analog clock on a Nokia 5110 screen](UnoR3-Nokia5110-AnalogClock-DS3231-RTC-OK)

## Other folders

| Folder | What's in it |
|--------|--------------|
| `Arduino_Pin_Outs_official_pdfs` | Official board pinout sheets |
| `zipped-libs` | The libraries these sketches use, as zips |
| `Drivers` | USB drivers: CH341 (for clone Uno and Nano boards) and micronucleus (for Digispark) |
| `attiny-bootloading-using-cmd-micronuclues` | Flashing the Digispark bootloader from the command line |
| `misc` | Notes: ATtiny85 sleep beyond 8 seconds, improving DS1307 accuracy, an HVSP fuse-reset circuit, avrdude with Cygwin |
| `tutorials` | Tutorial notes |
| `unchecked-examples` | Examples not yet tested |

## Use a sketch

Open the folder's `.ino` in the Arduino IDE, pick the board, and install the libraries named at
the top of the sketch (most are in `zipped-libs`). Digispark boards need the Digistump board
package.
