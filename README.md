# Awesome Web Serial [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Awesome resources for serial communication using the browser. Includes these very awesome APIs: Web Serial, Web Bluetooth, Web USB, Web HID, Web MIDI, Sensor, and Gamepad.

## Contents

- [Code utilities](#code-utilities)
- [Documentation / Implementation / Tutorials](#documentation--implementation--tutorials)
- [Demos](#demos)
	- [Terminals](#terminals)
- [Applications](#applications)
- [Compatible Devices](#compatible-devices)

## Code utilities

- [fromWebSerial](https://rxjs-ninja.tane.dev/modules/utility.html#fromwebserial) - RxJS Ninja utility function that returns the serial read data as an Observable, and can also receive an Observable to use as a write stream.
- [SimpleWebSerial](https://fmgrafikdesign.gitbook.io/simplewebserial/) - Easy-to-use library that allows web enthusiasts to easily connect an Arduino with their web project. Employs an event-driven coding style.
- [modbus-webserial](https://github.com/anttikotajarvi/modbus-webserial) - ES library for communicating with a Modbus-RTU serial device from the browser via WebSerial.

## Documentation / Implementation / Tutorials

- [MDN Official Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) - includes a deep dive into the API, example code, browser support, and other helpful links.
- [Google Codelab Getting Started with Web Serial](https://codelabs.developers.google.com/codelabs/web-serial#0) - Easy to follow starter project for use with the BBC micro:bit.
- [web.dev tutorial](https://web.dev/serial/) - goes into detail about various aspects of the API, includes details about signals and streams.
- [Web Serial API in practice: talking MSP to Betaflight](https://aveoni.com/blog/web-serial-api-betaflight-msp/index.html) - Talking to a Betaflight flight controller from a web page over Web Serial, with code for MSP framing and for replies that arrive split across reads.

## Demos

- [Custom controller and music game using Web Serial](https://github.com/louisfoster/paddle-game) - A kind of proof of concept of building a gaming system using just a few components, a microcontroller, and the Web Serial API (along with 2D canvas and Web Audio).
- [Web Serial API Example Project](https://github.com/louisfoster/serial-web-test) - A slightly more advanced "hello world" with a [live demo](https://louisfoster.github.io/serial-web-test/) (requires a serial device running the project's micropython code). Utilises 2 variable resistor values controlling 2 Web Audio API oscillators.

### Terminals

- [PWA serial terminal](https://github.com/GoogleChromeLabs/serial-terminal) - Offline-capable serial terminal by Google Chrome Labs to demonstrate Web Serial API.
- [dead link] ~~[Windows XP -inspired web serial controller](https://webserial.app/) - Fun demonstration of a serial communication tool that resembles the UI of the Windows XP desktop.~~
- [pineTERM](https://wespeakenglish.github.io/pineTERM/) - Modern web-based UART/serial terminal with hex/ASCII views, JSON command macros, and packet grouping, capable to handle huge overnight logs.
- [YenGear Serial Monitor](https://www.yengear.com/tools/serial-monitor/) - Browser-based serial terminal with HEX and text views, timestamps, log export, and CRC-16/MODBUS calculation.

## Applications

- [Kaluma IDE](https://kalumajs.org/ide/) - Browser-based IDE for a JavaScript runtime for the RP2040 that loads code onto the chip via Web Serial.
- [Piper MAKE](https://make.playpiper.com/) - Educational platform that uses a Blockly-like visual programming tool to write code and load it onto a Raspberry Pi Pico from the browser. Also, has a novel use of the File System Access API.
- [Adafruit ESP bootloader flashing tool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/) - "WebSerial ESPTool designed to be a web-capable option for programming ESP32-S2 boards". There's also a [tutorial](https://learn.adafruit.com/adafruit-metro-esp32-s2/web-serial-esptool) and [the code is available on Github](https://github.com/adafruit/Adafruit_WebSerial_ESPTool).
- [Espruino IDE](https://www.espruino.com/ide/) - An entire web-based IDE for programming the Espruino range of boards. Includes built-in tutorials, guides, and the IDE even has auto-complete.
- * [GaziDuino](https://github.com/Gazi-AI/GaziDuino) - Web-based Arduino IDE that compiles on a local server and flashes ESP32/Arduino directly from the browser via Web Serial (compatible with Android OTG).
- [VitalSync](https://xchart.com/automatic-monitoring) - Reads vitals from monitors and produces charting report.
- [PN532.js](https://github.com/taichunmin/pn532.js) - A JavaScript library for PN532 base on Web Bluetooth and Web Serial.
- [Wavecake](https://app.getwavecake.com/webdevice) - An IDE for sandboxing Web Serial, Web Bluetooth and other scripts. Examples scripts are included. Also supports UI elements and charts.
- [Phomemo-M02-Web](https://github.com/K0IN/Phomemo-M02-Web) - A offline capable Progessive web app to print images using a Phomemo M02 printer.
- [modbus-webui](https://anttikotajarvi.github.io/modbus-webui/) - Single file Modbus master web app for interfacing with modbus devices with advanced UX features.
- [polluSensWeb](https://github.com/WeSpeakEnglish/polluSensWeb) - Lightweight web-based serial interface and charting tool for visualizing and logging data from UART sensors (PM2.5, VOC, etc). JSON configurable, many sensors already in default JSON. 
- [SerialSpan](https://github.com/eleree/SerialSpan) - Self-hosted browser tool for sharing a Web Serial device with remote collaborators; the host approves access and server relay is available when direct WebRTC is not.
- [Pico File Manager](https://github.com/cyrils/pico-file-manager) - Browser-based file manager for Raspberry Pi Pico boards running MicroPython, with file editing and live serial output over Web Serial.
- [lrf-uart-protocol-decoder](https://github.com/ErdiTech/lrf-uart-protocol-decoder) - Web Serial and Python decoder for laser rangefinder and single-point LiDAR UART frames, with checksum checks and a [live demo](https://erditech.github.io/lrf-uart-protocol-decoder/) that connects to the module from the browser.
- [itwalks](https://github.com/abdumutalipabay0/itwalks) - Printable robot dog with twelve hobby servos whose [page](https://abdumutalipabay0.github.io/itwalks/) flashes the ESP32 over Web Serial, no Arduino IDE needed.

- [OpenSCQ30 Web](https://github.com/shunichi19990314-oss/openscq30-web) - Configure Soundcore P30i earbuds from the browser; Bluetooth Classic RFCOMM over Web Serial, with a [live demo](https://shunichi19990314-oss.github.io/openscq30-web/). No install or backend.

## Compatible Devices

- [BBC micro:bit](https://microbit.org/) - Educational microcontroller with tonnes of peripherals and lots of kid-friendly programming tools and projects, many based in the browser.
- [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) - ARM-based, cheap, microcontroller that can be programmed with Arduino C, Micropython, Circuitpython, and has serial available via its built-in USB port.
- [Arduino Uno](https://www.arduino.cc/en/Main/Products) - Entry-level microcontroller that can be used for web serial projects.
- [PN532](https://www.nxp.com/docs/en/user-guide/141520.pdf) - PN532 is an NFC RFID Module for Near Field Communication at 13.56MHz. It supports RFID reading and writing, and NFC function with Android phone.
