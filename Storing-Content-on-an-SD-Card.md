If your web content has grown too much and overflows your flash memory, it's time to move on to a different Storage. If you are using the ESP8266 or ESP32 platforms you can use the internal LittleFS filesystem, but if you are on a classic Arduino, the simplest thing is probably using an SD card. SD cards are cheap these days and if you are using an Ethernet Shield, chances are that you already have a slot for it ready to be used.

Webbino supports SD cards through the `SdStorage` object. Let's have a look at the *SDOnly* example.

## Code
```c
SdStorage sdStorage;
```
This is pretty simple: instead of the `FlashStorage` we have been using so far, we use the `SdStorage`.

```c
Serial.print (F("Initializing SD card..."));
if (!sdStorage.begin (SD_SS)) {
	Serial.println (F(" failed"));
	while (42)
		;
}
webserver.addStorage (sdStorage);
Serial.println (F(" done"));
```
This is what you have to do to initialize the `SdStorage`: it just needs to know which *Slave Select* pin to use to address the SD card. `SD_SS` was #defined at the top of the sketch to pin 4: this is the pin that the official Ethernet shield and most other shields use. If you are using a different one, you will have to pick the right one.

If the initialization failed, we'll block forever (*42* is *the answer to life, the universe and everything* and that includes *How long is forever?*) as probably the SD card was not inserted. We'd better wait for the user to insert one and press the Reset button.

## Things to keep in mind
- Support for SD cards must be enabled in [[the Configuration File]].
- More than one Content Storage can be added to the WebServer at the same time. If a file is found on more than one storage, it will be taken from the first matching one, so the order you add them in is important. The *SDWithFlashFallback* example shows how this lets you have a "fallback" `index.html` file on your flash that welcomes visitors when the SD card is not found, which can be useful if you need to take it off temporarily to update some files or retrieve some data.