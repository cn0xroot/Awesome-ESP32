# Awesome ESP32 Security & Hacking Projects

> A curated list of **open-source hacking, pentesting, RF, and physical-security projects you can build on a $4 ESP32**. Organized by category, with highlights and screenshots for the most notable projects.

[🇨🇳 中文版](README.zh-CN.md)

⚠️ **Legal & Ethical Use**: Most tools below are dual-use security research tools (access-control testing, RF analysis, BLE/WiFi pentesting, etc.). Only use them on devices and networks **you own or are explicitly authorized to test.**

---

## Table of Contents

- [✨ Featured Projects](#-featured-projects)
- [1. Tracking, Radar & Physical Access](#1-tracking-radar--physical-access)
- [2. Automotive & Hardware Bypass](#2-automotive--hardware-bypass)
- [3. RF & Wireless Exploitation](#3-rf--wireless-exploitation)
- [4. Keystroke Injection & Pentesting](#4-keystroke-injection--pentesting)
- [5. Off-Grid Comms, Physics & Covert Tools](#5-off-grid-comms-physics--covert-tools)
- [Known Gaps](#known-gaps-no-mature-open-source-project-found)
- [Related Third-Party Repos](#related-third-party-repos)
- [Contributing](#contributing)

---

## ✨ Featured Projects

A hand-picked gallery of the most polished, well-documented, and visually interesting projects in this list.

### [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)
<img src="https://raw.githubusercontent.com/justcallmekoko/ESP32Marauder/master/pictures/diy.png" width="480" alt="ESP32 Marauder device"/>

A pocket-sized WiFi/Bluetooth offensive & defensive toolkit. The flagship ESP32 security tool — if you only build one thing from this list, it's probably this one.
- **Core features**: WPA2 handshake sniffing, deauth/beacon-spam modules, Evil Portal captive-portal phishing templates, BLE scanning & spam, GPS-tagged wardriving, SD-card logging.
- **Highlights**: Huge community (ships pre-built for Cheap Yellow Display, M5Stack, LilyGo, etc.), active development, CLI + on-device GUI, Flipper-Zero-style aesthetic with a built-in display.

### [OpenHaystack](https://github.com/seemoo-lab/openhaystack)
<img src="https://raw.githubusercontent.com/seemoo-lab/openhaystack/main/Resources/FindMyOverview.png" width="480" alt="OpenHaystack Find My overview"/>

Turn any ESP32 into a global, SIM-free tracker by piggybacking on Apple's "Find My" crowd-sourced Bluetooth network.
- **Core features**: BLE advertisement broadcasting that mimics a lost Apple device, a companion macOS app to decrypt and plot the location reports.
- **Highlights**: Research project from TU Darmstadt (SEEMOO lab), published at USENIX Security; no AirTag or Apple ID needed; battery-optimized forks exist (`macless-haystack`).

### [TinyGS](https://github.com/tinygs/tinyGS)
<img src="https://raw.githubusercontent.com/tinygs/tinyGS/main/doc/images/TinyGS_dashboard.png" width="480" alt="TinyGS dashboard"/>

An open, crowd-sourced satellite ground-station network — catch live telemetry from LoRa satellites orbiting 500 km up.
- **Core features**: Auto-decodes satellite telemetry frames, uploads to a shared web dashboard, OTA firmware updates pushed from the server.
- **Highlights**: 2,000+ active ground stations worldwide, 100+ supported satellites, started as a weekend project for the FossaSat-1 CubeSat.

### [ESP-CSI](https://github.com/espressif/esp-csi)
<img src="https://raw.githubusercontent.com/espressif/esp-csi/master/docs/_static/esp_csi_device.png" width="480" alt="ESP-CSI sensing device"/>

Espressif's **official** Wi-Fi Channel State Information (CSI) sensing framework — turns ordinary WiFi signals into a radar.
- **Core features**: Human presence/motion detection, breathing/gesture sensing, wireless positioning, real-time visualization tool.
- **Highlights**: Backed directly by Espressif; third-party builds (e.g. `wifi-ghost`) extend it to detect people through solid walls.

### [WiFi Duck](https://github.com/spacehuhntech/WiFiDuck)
<img src="https://raw.githubusercontent.com/spacehuhntech/WiFiDuck/master/img/showcase.gif" width="480" alt="WiFi Duck showcase"/>

A web-controlled Rubber Ducky — fire keystroke-injection payloads from your phone's browser over WiFi.
- **Core features**: Hosts its own WiFi AP + web UI at `192.168.4.1`, stores DuckyScript payloads on-device (no SD card needed), runs scripts on demand.
- **Highlights**: From Spacehuhn Technologies (creators of the ESP8266 deauther); cheap BOM (Atmega32u4 + ESP8266/ESP32); MIT licensed.

### [LoRa APRS Tracker](https://github.com/lora-aprs/LoRa_APRS_Tracker)
<img src="https://raw.githubusercontent.com/lora-aprs/LoRa_APRS_Tracker/master/pics/Tracker.png" width="480" alt="LoRa APRS Tracker on TTGO T-Beam"/>

Turns a TTGO T-Beam into a full amateur-radio APRS tracker — transmits live GPS position over ham frequencies.
- **Core features**: GPS + LoRa APRS beaconing, OLED status display, configurable symbol/callsign, battery monitoring via AXP192/AXP2101.
- **Highlights**: Actively maintained (CA2RXU fork), supports the newest LilyGO T-Beam Supreme and Heltec Wireless Tracker boards.

### [ESP32 NAT Router](https://github.com/martin-ger/esp32_nat_router)
<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Index.png" width="480" alt="ESP32 NAT Router web UI"/>

Turns an ESP32 into a portable WiFi range extender / NAT router — with a built-in firewall.
- **Core features**: AP↔STA/Ethernet NAT routing, web UI configuration, WPA2-Enterprise support, 4-rule stateless ACL firewall.
- **Highlights**: 1,400+ GitHub stars; works on ESP32, C3, C5, C6, S3, and WT32-ETH01; doubles as the closest thing to a "micro hardware firewall" on this list.

### [ESP32 Wardriver](https://github.com/dkyazzentwatwa/esp32-gps-wifi-wigle)
<img src="https://raw.githubusercontent.com/dkyazzentwatwa/esp32-gps-wifi-wigle/master/wardriver1.jpg" width="480" alt="ESP32 wardriving rig"/>

A complete GPS + WiFi + SD-card wardriving rig that exports straight to WiGLE CSV format.
- **Core features**: OLED display, RTC, GPS logging every 15s, WiFi AP scanning, SD card storage.
- **Highlights**: Simple, hobbyist-friendly BOM; direct WiGLE upload compatibility; see also `wardriver_rev3` for a more advanced hardware revision.

### [ESP32-CAM + Telegram Spycam](https://github.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram)
<img src="https://raw.githubusercontent.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram/master/Images/ESP32-CAM-Shield-Telegram-Project.jpg" width="480" alt="ESP32-CAM Telegram shield"/>

A motion-triggered camera that pushes photos straight to a private Telegram bot — no cloud account, no subscription.
- **Core features**: PIR-triggered photo capture, Telegram Bot API integration, remote flash/output control, sensor-reading requests on demand.
- **Highlights**: Dedicated custom PCB shield design (Gerbers included); from Random Nerd Tutorials, one of the most reproduced ESP32-CAM builds online.

### [Thermal Camera (MLX90640 + ESP32)](https://github.com/jamesdanielv/thermal_cam_mlx90640)
<img src="https://raw.githubusercontent.com/jamesdanielv/thermal_cam_mlx90640/master/IMG_6103.png" width="480" alt="MLX90640 thermal camera on ESP32"/>

Turns a $60 thermal array sensor + ESP32 into a pocket thermal camera — find hidden heat signatures, overheating electronics, or insulation leaks.
- **Core features**: 32×24 pixel thermopile array over I²C, live visualization, calibrated readings.
- **Highlights**: Direct hardware wiring reference; Adafruit and SparkFun both maintain compatible driver libraries if you want a more polished build.

### [Retro-Go](https://github.com/ducalex/retro-go) *(bonus — not security, just fun)*
<img src="https://raw.githubusercontent.com/ducalex/retro-go/master/assets/retro-go-preview.jpg" width="480" alt="Retro-Go emulator preview"/>

Because not every ESP32 project needs to be an attack tool — play Game Boy, NES, SMS and Game Gear games on a coin-sized battery-powered console.
- **Core features**: Multi-system emulation (GB/GBC/NES/SMS/PCE/MSX), built-in ROM browser/launcher, save states.
- **Highlights**: The de-facto standard firmware for ODROID-GO-style ESP32 handhelds; GPLv2 licensed.

---

## 1. Tracking, Radar & Physical Access

| # | Project | Repository | Core Feature |
|---|---------|------------|---------------|
| 1 | Wi-Fi Radar | [espressif/esp-csi](https://github.com/espressif/esp-csi) | Through-wall motion/presence sensing via WiFi CSI. Third-party: [heyfinal/wifi-ghost](https://github.com/heyfinal/wifi-ghost) |
| 2 | Satellite Ground Station | [tinygs/tinyGS](https://github.com/tinygs/tinyGS) | Crowd-sourced LoRa satellite ground-station network |
| 3 | Free Worldwide GPS | [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) | Tracks via Apple's Find My network, no AirTag needed. Power-optimized fork: [dchristl/macless-haystack](https://github.com/dchristl/macless-haystack) |
| 4 | Badge Reader Wiretap | [octosavvi/ESPKey](https://github.com/octosavvi/ESPKey) | Wiegand badge-reader logger / replay / micro door-controller |
| 5 | Magstripe Emulation | [samyk/magspoof](https://github.com/samyk/magspoof) | Wireless magstripe emulator (original is ATtiny85, not ESP32). ESP32-adjacent commercial build: [ElectronicCats/magspoof](https://github.com/ElectronicCats/magspoof) |
| 6 | Sub-GHz Gate Replay | [cifertech/daeva](https://github.com/cifertech/daeva), [simondankelmann/Esp32-SubGhz](https://github.com/simondankelmann/Esp32-SubGhz) | 315/433 MHz capture & replay (fixed-code only — rolling codes can't be replayed) |
| 7 | Covert Audio Bug | *No single authoritative repo found* | Concept: ESP32 I2S mic + WiFi audio streaming |
| 8 | Passive Foot Traffic Sniffer | [jcbhmr/macounter](https://github.com/jcbhmr/macounter), [ETS-PoliTO/esp32-sniffer](https://github.com/ETS-PoliTO/esp32-sniffer) | Probe-request MAC counting for foot-traffic estimation (MAC randomization reduces accuracy) |
| 9 | Elevator Floor Override | *No public repo found* | Highly vendor/model-specific relay protocols |
| 10 | NFC/RFID Cloner | [cifertech/ESP32-DIV](https://github.com/cifertech/ESP32-DIV), [optiv/doppelganger](https://github.com/optiv/doppelganger) | 13.56 MHz HF tag read/clone via PN532 |

## 2. Automotive & Hardware Bypass

| # | Project | Repository | Core Feature |
|---|---------|------------|---------------|
| 11 | Car Network Injection (TWAI) | [sdp8483/ESP32-Arduino-CAN](https://github.com/sdp8483/ESP32-Arduino-CAN), [meatpiHQ/wican-fw](https://github.com/meatpiHQ/wican-fw) | ESP32's built-in CAN (TWAI) controller for raw frame injection |
| 12 | Digital Dashboard Hijacker | *No dedicated repo* | Depends on the same CAN libraries; dashboard DBC protocols are vehicle-specific |
| 13 | Wireless Telemetry Logger | [meatpiHQ/wican-fw](https://github.com/meatpiHQ/wican-fw), [limiter121/esp32-obd2-emulator](https://github.com/limiter121/esp32-obd2-emulator) | Live OBD-II PID/DTC reading over WiFi |
| 14 | Remote Horn & Light Trigger | *No dedicated repo* | Depends on vehicle-specific BCM protocols |
| 15 | Keyless Entry Sniffer | [cifertech/daeva](https://github.com/cifertech/daeva) and other Sub-GHz tools | Captures unencrypted fob signals (rolling-code fobs cannot be trivially replayed) |
| 16 | In-Circuit SPI Flash Dumper | [lukepfjo/ESP-SPI-Flasher](https://github.com/lukepfjo/ESP-SPI-Flasher) | Turns ESP8266/ESP32 into an SPI flash programmer/dumper |
| 17 | High-Precision Power Glitcher | [MKesenheimer/fault-injection-library](https://github.com/MKesenheimer/fault-injection-library) (findus), [unprovable/chipwhisperer](https://github.com/unprovable/chipwhisperer) | Voltage fault-injection toolchain capable of targeting ESP32 (glitcher hardware itself is Pico/ChipWhisperer, not ESP32) |
| 18 | Smart Lock Jammer | *No public repo* | 2.4 GHz jamming is illegal in most jurisdictions |
| 19 | Tamper Switch Logger | *No dedicated repo* | Generic GPIO interrupt logging |
| 20 | Alarm Siren Silencer | [cifertech/daeva](https://github.com/cifertech/daeva) | 433 MHz capture/replay applicable to home-alarm RF analysis |

## 3. RF & Wireless Exploitation

| # | Project | Repository | Core Feature |
|---|---------|------------|---------------|
| 21 | Device Crasher (SourApple) | [RapierXbox/ESP32-Sour-Apple](https://github.com/RapierXbox/ESP32-Sour-Apple) | BLE popup-flood for iOS devices (reportedly weakened on iOS 17.3+) |
| 22 | Wi-Fi Handshake Sniffer | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | WPA2 4-way handshake capture — see [Featured](#-featured-projects) |
| 23 | Rogue Captive Portal (Evil Portal) | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) + templates [kleo/evilportals](https://github.com/kleo/evilportals) | Fake public-WiFi login portal |
| 24 | Wi-Fi Deauthentication | [spacehuhn/esp8266_deauther](https://github.com/spacehuhn/esp8266_deauther) (original), rolled into [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | 802.11 management-frame deauth |
| 25 | Karma AP Spoofer | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | AP/probe-response modules (confirm exact "Karma" naming in current wiki) |
| 26 | Direct FM Radio Broadcast | [Alexxdal/ESP32FMRadio](https://github.com/Alexxdal/ESP32FMRadio) | FM carrier via APLL through a single GPIO/I2S MCLK pin (no RDS) |
| 27 | BLE Proximity Beacon Spoofer | [tobozo/ESP32-BLEBeaconSpam](https://github.com/tobozo/ESP32-BLEBeaconSpam) | Mass iBeacon broadcast spoofing |
| 28 | Wi-Fi Packet Monitor | [ETS-PoliTO/esp32-sniffer](https://github.com/ETS-PoliTO/esp32-sniffer), [jcbhmr/macounter](https://github.com/jcbhmr/macounter) | Promiscuous-mode frame sniffing for people counting |
| 29 | Smart Meter RF Sniffer | [NorthernMan54/rtl_433_ESP](https://github.com/NorthernMan54/rtl_433_ESP), [genestealer/everblu-meters-esp8266-improved](https://github.com/genestealer/everblu-meters-esp8266-improved) | rtl_433 decoder port to ESP32+CC1101/SX127x; EverBlu water/gas meter reader |
| 30 | Universal Infrared Blaster | [pedrominatel/tv-b-gone](https://components.espressif.com/components/pedrominatel/tv-b-gone) (ESP-IDF component, part of Bruce firmware) | TV-B-Gone-style power-off code sweep |

## 4. Keystroke Injection & Pentesting

| # | Project | Repository | Core Feature |
|---|---------|------------|---------------|
| 31 | Wireless Keystroke Injector | [T-vK/ESP32-BLE-Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard) | BLE HID keyboard emulation |
| 32 | Wired BadUSB (ESP32-S2/S3) | [CapibaraZero/DuckyESP](https://github.com/CapibaraZero/DuckyESP), [i-am-shodan/USBArmyKnife](https://github.com/i-am-shodan/USBArmyKnife) | Native USB HID running DuckyScript payloads |
| 33 | In-Line Hardware Keylogger | [therealdreg/okhi](https://github.com/therealdreg/okhi), [Itsmmdoha/duckLogger](https://github.com/Itsmmdoha/duckLogger), [alpsayin/keyboard-interceptor-micropython](https://github.com/alpsayin/keyboard-interceptor-micropython) | USB/PS2 keyboard passthrough + WiFi exfil |
| 34 | USB Mouse Jiggler | [espressif/esp-iot-solution](https://github.com/espressif/esp-iot-solution) (usb_hid_device example) | Native USB HID mouse-move loop to defeat idle lock |
| 35 | Web-Controlled Rubber Ducky | [spacehuhntech/WiFiDuck](https://github.com/spacehuhntech/WiFiDuck) | See [Featured](#-featured-projects) |
| 36 | Citywide Wardriving Rig | [dkyazzentwatwa/esp32-gps-wifi-wigle](https://github.com/dkyazzentwatwa/esp32-gps-wifi-wigle), [JosephHewitt/wardriver_rev3](https://github.com/JosephHewitt/wardriver_rev3) | See [Featured](#-featured-projects) |
| 37 | DNS Poisoner | [espressif/esp-protocols](https://github.com/espressif/esp-protocols) (dns_server component), [Jael-G/CAT-tive-Portal](https://github.com/Jael-G/CAT-tive-Portal) | LAN DNS hijack to a custom landing page |
| 38 | Micro Hardware Firewall | [yippiez/esp-netfilter](https://github.com/yippiez/esp-netfilter), [martin-ger/esp32_nat_router](https://github.com/martin-ger/esp32_nat_router) (built-in ACLs) | Packet block/filter across interfaces — see [Featured](#-featured-projects) |
| 39 | Wi-Fi Range Extender & NAT Router | [martin-ger/esp32_nat_router](https://github.com/martin-ger/esp32_nat_router) | See [Featured](#-featured-projects) |
| 40 | Battery-Powered Tor Proxy | [briand-hub/toresp32](https://github.com/briand-hub/toresp32) | Tor client/proxy running on ESP32 (unmaintained since 2021) |

## 5. Off-Grid Comms, Physics & Covert Tools

| # | Project | Repository | Core Feature |
|---|---------|------------|---------------|
| 41 | Off-Grid Text Communicator | [meshtastic/firmware](https://github.com/meshtastic/firmware) | Encrypted LoRa mesh text network, miles of range without cell towers |
| 42 | NOAA Weather Satellite Decoder | No turnkey ESP32 decoder yet, but [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr) now makes an ESP32 itself a receive-only SDR front-end covering 100–6000 MHz (including 137 MHz APT); decoding still happens off-chip via the browser viewer or GNU Radio. Software decoder: [martinber/noaa-apt](https://github.com/martinber/noaa-apt) | See [Related Third-Party Repos](#related-third-party-repos) |
| 43 | APRS Ham Radio Tracker | [lora-aprs/LoRa_APRS_Tracker](https://github.com/lora-aprs/LoRa_APRS_Tracker) | See [Featured](#-featured-projects) |
| 44 | Disaster Mesh Emergency Beacon | [meshtastic/firmware](https://github.com/meshtastic/firmware), [Call-for-Code/ClusterDuck-Protocol](https://github.com/Call-for-Code/ClusterDuck-Protocol), [sudomesh/disaster-radio](https://github.com/sudomesh/disaster-radio) | ClusterDuck Protocol (IBM Call for Code) is purpose-built for disaster mesh + captive-portal SOS |
| 45 | Silent Ultrasonic Mic Commander | [USSLab/DolphinAttack](https://github.com/USSLab/DolphinAttack) | Official DolphinAttack research code (not ESP32-native; unmaintained since 2021) |
| 46 | Laser Audio Listener | *No public repo found* | Optical/analog circuit (laser + photodiode); no ESP32 firmware found, see [ECE4760 reference](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2012/jdk244_bds88/jdk244_bds88/) |
| 47 | Motion-Activated Spycam | [RuiSantosdotme/ESP32-CAM-Shield-Telegram](https://github.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram), [m3rcurylake/telecam](https://github.com/m3rcurylake/telecam) | See [Featured](#-featured-projects) |
| 48 | Thermal Imaging Camera | [linkineo/REDar](https://github.com/linkineo/REDar), [jamesdanielv/thermal_cam_mlx90640](https://github.com/jamesdanielv/thermal_cam_mlx90640) | See [Featured](#-featured-projects) |
| 49 | SSDP & UPnP Scanner | [yellobyte/SoapESP32](https://github.com/yellobyte/SoapESP32), [luc-github/ESP32SSDP](https://github.com/luc-github/ESP32SSDP) | DLNA/UPnP media-server discovery and browsing |
| 50 | Battery-Powered Retro Game Console | [ducalex/retro-go](https://github.com/ducalex/retro-go) | See [Featured](#-featured-projects) |

---

## Known Gaps (no mature open-source project found)

A handful of items from the original list have **no mature, reusable open-source project** on GitHub, for one of these reasons:

| # | Item | Why no project exists |
|---|------|------------------------|
| 9 | Elevator Floor Override | Vendor/model-specific relay protocols, no public standard |
| 12 | Digital Dashboard Hijacker | Depends on per-vehicle CAN DBC definitions |
| 14 | Remote Horn & Light Trigger | Depends on proprietary BCM protocols |
| 18 | Smart Lock Jammer | Active 2.4 GHz jamming is illegal in most countries |
| 19 | Tamper Switch Bypass Logger | Too generic (plain GPIO interrupt logging) to form a named project |
| 42 | NOAA Weather Satellite Decoder | *Partially closed* — [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr) (Dec 2026) uses an undocumented debug path on ESP32 radios to capture raw I/Q, turning a stock ESP32 into an SDR front-end on its own; full APT decode still needs companion software |
| 46 | Laser Audio Listener | Purely analog/optical circuit; no ESP32 firmware implementation found |

If you know of a project that fills one of these gaps, please open a PR!

---

## Related Third-Party Repos

Three more ESP32 projects that don't map onto a single item in the list above, but push the hardware in directions worth knowing about.

### [ESP32 iPhone Agent](https://github.com/onehumanbeing/esp32-iphone-agent)
<img src="https://raw.githubusercontent.com/onehumanbeing/esp32-iphone-agent/main/docs/images/demo.gif" width="260" alt="ESP32 iPhone Agent completing a Duolingo lesson unattended"/>

An AI agent that drives a **real, unmodified iPhone** — no jailbreak, no Mac, no Xcode. A ~$7 ESP32-S3 board is the agent's eyes (reads the screen over AirPlay/H.264) and hands (sends taps/swipes as USB or Bluetooth HID through AssistiveTouch).
- **Core features**: AirPlay screen capture over Wi-Fi, USB/BLE HID input injection, an on-device vision-grounding model (`Manina-4B-HD-1.0`, open-weight) that locates UI elements and plans actions, step recording/replay, works on iOS 16.4+ and Android 6.0+.
- **Highlights**: MIT licensed; covered by Hackaday and Digital Trends; demo above shows the agent completing a Duolingo lesson fully unattended at 8× speed.

### [ESP32 eUICC](https://github.com/cyyself/esp32-euicc)
<img src="https://raw.githubusercontent.com/cyyself/esp32-euicc/master/docs/images/esp32-euicc-nekokolpa2.jpg" width="320" alt="ESP32-S3 wired to a SIM adapter, managed over BLE by NekokoLPA2"/>

Firmware that turns an ESP32-S3 into a **consumer eUICC** (GSMA SGP.22 v2.2.2) — wire it to a phone's SIM contacts and any LPA can download, enable, and delete eSIM profiles on it like a real eSIM chip.
- **Core features**: Full ISO 7816-3 smart-card interface, USIM/ISIM/CSIM support, Remote SIM Provisioning (profile download, SCP03t, OTA via SMS-PP), manageable simultaneously over the SIM contacts, USB CCID, and Bluetooth LE (compatible with NekokoLPA2, BLE-eSIM, 9eSIM).
- **Highlights**: Ships the public GSMA SGP.26 test certificates for safe experimentation; Rust `no_std` core shared between firmware and host-side Python test suite; optional Java Card applet runtime.

### [ESP-SDR (ESPARGOS)](https://github.com/ESPARGOS/esp-sdr)
<img src="https://raw.githubusercontent.com/ESPARGOS/esp-web-sdr/main/docs/spectrum-demo.jpg" width="420" alt="ESP-WebSDR live spectrum and waterfall in the browser"/>

Turns the Wi-Fi/Bluetooth radio **already inside an ordinary ESP32** into a receive-only software-defined radio — no extra SDR hardware required.
- **Core features**: Captures raw I/Q samples via an undocumented debug path that bypasses the fixed-function WiFi modem; tunable 100–6000 MHz (PLL lock range centers around 2.4/5 GHz); on-chip FFT spectrum mode; browser-based flashing and live waterfall viewer ([ESP-WebSDR](https://github.com/ESPARGOS/esp-web-sdr), screenshot above) over WebSerial/WebUSB — works even in Chrome on Android.
- **Highlights**: Supports nearly every ESP32 variant (original ESP32 through C2/C3/C5/C6/C61/H2/S2/S3); for continuous streaming into Gqrx/GNU Radio use companion project [SoapyESPSDR](https://github.com/ESPARGOS/SoapyESPSDR); directly relevant to item **#1** (WiFi CSI sensing) and **#42** (satellite/APT reception) above — see the updated note there.

---

## Contributing

PRs welcome! Please:
1. Only submit projects that actually run on ESP32/ESP32-S2/S3/C3/C5/C6 hardware.
2. Verify the repo link works and is still maintained (or clearly mark it archived/unmaintained).
3. Add a one-line "Core Feature" description — no marketing fluff.
4. For the Featured section, only add a screenshot if it's hosted directly in the upstream repo (link to the raw file, don't re-upload).

## License

This list is released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain. Linked projects retain their own licenses; check each repository before use.
