# Phillip B. Rose

I'm a California attorney who builds my own hardware and software. Most of what I build is for my boat, a Tollycraft 26' sedan, and for the mobile law office I work from. I build with help from Grok tools.

## Philia boat gauges

<img src="philia-gauges.png" alt="Philia boat gauges app running on my phone, with left and right gas tank gauges and a battery voltage gauge" width="320" align="right">

Philia is my boat instrument panel. It is a web page served by an ESP32-S3 over the board’s own Wi-Fi, and I open it on my phone. The screenshot shows it running on my phone. This later ESP32-S3 version is the one that works. I am still refining it, and not every gauge is perfect yet. The earlier Raspberry Pi Pico attempts did not work.

The code is in [little-dipper-gauges](https://github.com/phillipbrose/little-dipper-gauges). A full parts and wiring list is in that repository’s [HARDWARE.md](https://github.com/phillipbrose/little-dipper-gauges/blob/diesel-heater/HARDWARE.md).

I also drew wiring diagrams for the gauges: [WIRING.md](https://github.com/phillipbrose/little-dipper-gauges/blob/diesel-heater/WIRING.md).

<img src="https://raw.githubusercontent.com/phillipbrose/little-dipper-gauges/diesel-heater/wiring/01-system-overview.png" alt="Wiring overview of the Philia boat gauges: senders through dividers to the ESP32-S3, with a phone over WiFi" width="600">

- **Engine gauge over WiFi:** an ESP32-based gauge that sends engine readings to the app.
- **Fuel:** left and right tank gauges, with readings from the analog senders and from digital sensors shown side by side.
- **Water and black water:** tank level gauges for the fresh-water and black-water tanks (planned).
- **Battery voltage:** a volts gauge for the electrical system.
- **Diagnostics and settings:** tabs for checking sensors and configuring the gauges.

**Parts and software**

- Lonely Binary ESP32-S3 Gold (N16R8), after I scrapped a classic ESP32 clone that failed
- The boat’s existing Faria tachometer, temperature, oil, and fuel gauges
- Holley fuel-level senders, read through 0–25 V divider modules
- A PC817 optocoupler for the tach signal
- A 12 V to 5 V USB-C supply, in a weatherproof box
- Arduino IDE 2.x and the Espressif ESP32 core
- OpenCPN, for NMEA to the VHF (work in progress)
- Earlier Pico W attempts (MSD coil, ACS712, Holley, Mopar senders) that did not work

<br clear="right">

<img src="gauge-panel.jpg" alt="Front of the gauge panel" width="360"> <img src="gauge-panel-wiring.jpg" alt="Wiring behind the gauge panel running to controller boards inside the enclosure" width="360">

<img src="gauge-panel-live.gif" alt="The gauge panel live, with the tachometer and oil pressure needles rising" width="360">

*The gauge panel live: the tachometer climbs from about 800 to 1,000 RPM and the oil pressure rises with it.*

*Left: the gauge panel, with a Faria tachometer, engine temperature, oil pressure, and left and right fuel gauges. Right: behind the panel, the gauge wiring runs to the controller boards inside the enclosure.*

<img src="gauge-wiring-converters.jpg" alt="Inside the gauge enclosure: wiring on the back of the gauges and two 12V/24V-to-5V USB-C DC-DC converters" width="360">

*Inside the enclosure: the wiring on the back of the gauges, with two 12V/24V-to-5V USB-C DC-DC converters mounted at the top.*

<img src="engine-compartment.jpg" alt="The boat's engine compartment with its wiring" width="300">

*The engine compartment.*

## Boat communications

I'm also working on improving the boat's other communications systems. The plan is to feed OpenCPN into the VHF radio’s NMEA input, feed a GPS into the VHF as well, and use Starlink with an OpenWrt router. That work is still in progress.

## Local AI workstation

I'm repurposing my 2019 computer hardware into a local AI server to test how efficiently older hardware can run newer models. The parts list, software plan, and build log are in [local-ai-workstation](https://github.com/phillipbrose/local-ai-workstation).

## Mobile law office

I build applications for my mobile law office using Raspberry Pi Pico, ESP32, and other hardware.

## Websites and automation

- [RosePrivateAI.com](https://roseprivateai.com)
- [pbrlegal.com](https://www.pbrlegal.com)
- [pbr-realestate.com](https://www.pbr-realestate.com)

I also build automations and AI assistants that run my firm's day-to-day work.

*This page is a work in progress. I'll add photos, wiring notes, and code as the builds come along.*
