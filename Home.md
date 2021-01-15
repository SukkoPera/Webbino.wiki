**Welcome to the Webbino wiki!**

Webbino is a webserver for Arduino.  I originally wrote it for my [SmartStrip project](https://github.com/SukkoPera/SmartStrip), which required several unique features which were not present in other webservers that were available at the time:
- Compatible with many network interfaces:
  - WizNet W5100: Original Ethernet Shield
  - WizNet W5500: [Ethernet Shield 2](https://store.arduino.cc/arduino-ethernet-shield-2)
  - ENC28J60: [KMTronic DINo](http://sigma-shop.com/product/72/web-internet-ethernet-controlled-relay-board-arduino-compatible-rs485-usb.html) (ATmega328-based version)
  - [Teensy 4.1 Native Ethernet](https://www.pjrc.com/store/teensy41.html)
  - WINC1500 (Wi-Fi): [WiFi Shield 101](https://www.arduino.cc/en/Main/ArduinoWiFiShield101), [MKR1000](https://www.arduino.cc/en/Main/ArduinoMKR1000) - EXPERIMENTAL, MIGHT NOT WORK!
  - ESP8266 (Wi-Fi): Either as an add-on to Arduino, like the MLT shield, or standalone like [NodeMCU](http://www.nodemcu.com), WeMos D1/[D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html), etc...
  - [ESP32 (Wi-Fi)](http://esp32.net)
- HTML pages and other data can be embedded in the code. This avoids the need of an SD card for simple sites.
- If you prefer, HTML pages can also be stored on an SD card (long file names are supported!)
- Tags like `$WHATEVER$` in HTML pages can be replaced at page request time, allowing the delivery of dynamic contents.
- Arbitrary functions can be associated to a page, to perform any needed actions.

To learn how to use the library, I strongly recommend to have a look at the vast number of examples that are included with it. This wiki will help you when that is not enough :). Use the menu on the right to navigate.