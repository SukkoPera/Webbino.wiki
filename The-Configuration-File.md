Certain features of Webbino need to be configured in one of its source files: it is named `webbino_config.h` and you will find it in the `src` subdirectory of the Webbino library directory. Libraries are usually installed in the `libraries` subdirectory of your Arduino sketch directory, by the way.

All the settings there have a comment that explains their purpose.

**Note that *Enabling* means *removing the comment mark*, while *disabling* means *adding back the comment mark***

## Platform selection
The most important setting is the first one you'll find in the file, that is the platform selection. You will have to enable **only one** of the subsequent lines, corresponding to the platform you will be using.

### #define WEBBINO_USE_WIZ5100
This supports the original Ethernet Shield, it has no external dependencies and can be used straight away.

### #define WEBBINO_USE_WIZ5500
This supports the official Arduino Ethernet Shield 2, originally released by arduino.org. It requires the *Ethernet 2* library which can be installed through the Library Manager in the Arduino IDE.

### #define WEBBINO_USE_ENC28J60
This supports the ENC28J60 Ethernet Controller through the [EtherCard library](https://github.com/jcw/ethercard/) library, which is recommended on microcontrollers/boards with limited resources, such as the Uno. It has some limitations and uses a lot of RAM for the packet buffer, which is currently set at 800 bytes including TCP/IP headers, leaving about 750 bytes for data to be sent to the client. Since the library also forces all communications to be single-packet, about 750 bytes is the maximum size of any data that is exchanged between server and client (i.e.: of webpages). See below for an alternative.

### #define WEBBINO_USE_ENC28J60_UIP
This is an alternative for the ENC28J60 Ethernet Controller which uses the [UIPEthernet library](https://github.com/UIPEthernet/UIPEthernet). It is more complete but heavier on resource usage, so it is only recommended on more powerful platforms, such as the Arduino Mega, Due or on boards based on STM32 microcontrollers.

### #define WEBBINO_USE_ESP8266
Supports the ESP8266 WiFi module as an add-on to Arduino. You will need Bruno Portaluri's WiFiEsp library available in the Library Manager or at https://github.com/bportaluri/WiFiEsp.

### #define WEBBINO_USE_ESP8266_STANDALONE
Supports the ESP8266 as a standalone board. You will need to install the ESP8266 core, available at https://github.com/esp8266/Arduino.

### #define WEBBINO_USE_WIFI
Supports the [original Arduino WiFi shield](https://store.arduino.cc/arduino-wifi-shield) (untested) **AND** the ESP32 as a standalone board. For the latter you will need to install the [ESP32 core](https://github.com/espressif/arduino-esp32).

### #define WEBBINO_USE_WIFI101
Supports WINC1500-based shields through the *WiFi101* library that can be installed through the Library Manager. Note that **this is currently experimental and might not work.**

### #define WEBBINO_USE_FISHINO
Supports the WiFi module available on [Fishino boards](https://www.fishino.com/home.html). It requires [the Fishino package](https://www.fishino.com/arduino-ide-packages.html).

### #define WEBBINO_USE_DIGIFI
Supports Digistump's [DigiX](http://digistump.com/products/50) clone of the Arduino Due board, which has an onboard WiFi controller. Please get in touch with me if you need to use this.

### #define WEBBINO_USE_TEENSY41_NATIVE
Supports the native Ethernet controller built in the MCU used on PJRC's Teensy 4.1 board. This requires installing the [Teensyduino support package](https://www.pjrc.com/teensy/td_download.html).
