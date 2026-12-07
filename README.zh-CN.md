# Awesome ESP32 安全与黑客项目合集

> 精选整理的 **基于一颗 $4 ESP32 就能做的开源黑客/渗透测试/射频/物理安全项目**。按类别分组,重点项目附截图与核心亮点介绍。

[🇺🇸 English](README.md)

⚠️ **合法合规使用提示**:以下大多数工具都是双用途安全研究工具(门禁测试、RF 分析、BLE/WiFi 渗透测试等)。仅应在**你拥有或已获得明确授权**的设备/网络上使用。

---

## 目录

- [✨ 精选重点项目](#-精选重点项目)
- [一、追踪、雷达与物理门禁](#一追踪雷达与物理门禁)
- [二、汽车网络与硬件绕过](#二汽车网络与硬件绕过)
- [三、射频与无线利用](#三射频与无线利用)
- [四、按键注入与渗透测试](#四按键注入与渗透测试)
- [五、离网通信、物理与隐蔽工具](#五离网通信物理与隐蔽工具)
- [未找到开源项目的条目](#未找到开源项目的条目)
- [第三方相关仓库](#第三方相关仓库)
- [贡献指南](#贡献指南)

---

## ✨ 精选重点项目

以下是本清单中文档最完善、最具代表性、也最"好看"的项目,附带来自官方仓库的真实截图。

### [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)
<img src="https://raw.githubusercontent.com/justcallmekoko/ESP32Marauder/master/pictures/diy.png" width="480" alt="ESP32 Marauder 设备实物"/>

口袋大小的 WiFi/蓝牙攻防工具套件。整个清单里的"旗舰级"项目——如果只想做一个,大概率就是它。
- **核心功能**:WPA2 四次握手嗅探、Deauth/Beacon 洪泛模块、Evil Portal 钓鱼门户模板、BLE 扫描与洪泛、GPS 打点 Wardriving、SD 卡日志记录。
- **亮点**:社区极其庞大(官方支持 Cheap Yellow Display、M5Stack、LilyGo 等多种板卡预编译固件)、持续活跃开发、CLI + 板载 GUI 双模式,自带屏幕,外观风格类似 Flipper Zero。

### [OpenHaystack](https://github.com/seemoo-lab/openhaystack)
<img src="https://raw.githubusercontent.com/seemoo-lab/openhaystack/main/Resources/FindMyOverview.png" width="480" alt="OpenHaystack Find My 概览"/>

借助苹果"查找"(Find My)众包蓝牙网络,让任意一颗 ESP32 变成全球免 SIM 卡追踪器。
- **核心功能**:广播模拟丢失苹果设备的 BLE 广播包;配套 macOS 应用解密并在地图上显示位置上报。
- **亮点**:来自达姆施塔特工业大学(SEEMOO 实验室)的研究项目,发表于 USENIX Security;不需要 AirTag 或 Apple ID;社区有更省电的衍生版本(`macless-haystack`)。

### [TinyGS](https://github.com/tinygs/tinyGS)
<img src="https://raw.githubusercontent.com/tinygs/tinyGS/main/doc/images/TinyGS_dashboard.png" width="480" alt="TinyGS 仪表盘"/>

开放、众包式的卫星地面站网络——捕获 500 公里高空 LoRa 卫星发回的实时遥测数据。
- **核心功能**:自动解码卫星遥测帧、上传至共享 Web 仪表盘、服务器端推送 OTA 固件更新。
- **亮点**:全球超过 2,000 个活跃地面站、支持 100+ 颗卫星;项目最初只是为 FossaSat-1 立方星做的一个"周末项目"。

### [ESP-CSI](https://github.com/espressif/esp-csi)
<img src="https://raw.githubusercontent.com/espressif/esp-csi/master/docs/_static/esp_csi_device.png" width="480" alt="ESP-CSI 感知设备"/>

乐鑫官方推出的 WiFi 信道状态信息(CSI)感知框架——把普通 WiFi 信号变成一部"雷达"。
- **核心功能**:人体存在/移动检测、呼吸/手势感知、无线定位、实时可视化工具。
- **亮点**:乐鑫官方维护;第三方项目(如 `wifi-ghost`)在此基础上扩展实现了穿墙检测人体。

### [WiFi Duck](https://github.com/spacehuhntech/WiFiDuck)
<img src="https://raw.githubusercontent.com/spacehuhntech/WiFiDuck/master/img/showcase.gif" width="480" alt="WiFi Duck 演示"/>

网页控制的 Rubber Ducky——用手机浏览器通过 WiFi 远程触发按键注入脚本。
- **核心功能**:自建 WiFi AP + Web 控制面板(192.168.4.1)、脚本直接存在设备上(无需 SD 卡)、按需运行 DuckyScript 脚本。
- **亮点**:来自 Spacehuhn Technologies(ESP8266 deauther 的作者);BOM 便宜(Atmega32u4 + ESP8266/ESP32);MIT 协议开源。

### [LoRa APRS Tracker](https://github.com/lora-aprs/LoRa_APRS_Tracker)
<img src="https://raw.githubusercontent.com/lora-aprs/LoRa_APRS_Tracker/master/pics/Tracker.png" width="480" alt="TTGO T-Beam 上的 LoRa APRS Tracker"/>

把一块 TTGO T-Beam 变成完整的业余无线电 APRS 追踪器——通过 Ham 频段实时发送 GPS 位置。
- **核心功能**:GPS + LoRa APRS 信标发送、OLED 状态显示、可配置符号/呼号、通过 AXP192/AXP2101 监控电池电量。
- **亮点**:持续维护中(CA2RXU 分支),已支持最新的 LilyGO T-Beam Supreme 和 Heltec Wireless Tracker 板卡。

### [ESP32 NAT Router](https://github.com/martin-ger/esp32_nat_router)
<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Index.png" width="480" alt="ESP32 NAT Router Web 界面"/>

把 ESP32 变成便携式 WiFi 信号中继器/NAT 路由器——还自带防火墙。
- **核心功能**:AP↔STA/有线以太网 NAT 路由、Web UI 配置、支持 WPA2-Enterprise、内置 4 条规则的无状态 ACL 防火墙。
- **亮点**:GitHub 1,400+ star;支持 ESP32、C3、C5、C6、S3 及 WT32-ETH01;在本清单中也是最接近"微型硬件防火墙"的现成项目。

### [ESP32 Wardriver](https://github.com/dkyazzentwatwa/esp32-gps-wifi-wigle)
<img src="https://raw.githubusercontent.com/dkyazzentwatwa/esp32-gps-wifi-wigle/master/wardriver1.jpg" width="480" alt="ESP32 Wardriving 设备"/>

完整的 GPS + WiFi + SD 卡 Wardriving 套件,直接导出 WiGLE 兼容的 CSV 格式。
- **核心功能**:OLED 显示屏、RTC 实时时钟、每 15 秒记录一次 GPS、WiFi AP 扫描、SD 卡存储。
- **亮点**:BOM 简单,适合新手;可直接上传至 WiGLE;另见更高级硬件版本 `wardriver_rev3`。

### [ESP32-CAM + Telegram 偷拍相机](https://github.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram)
<img src="https://raw.githubusercontent.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram/master/Images/ESP32-CAM-Shield-Telegram-Project.jpg" width="480" alt="ESP32-CAM Telegram 扩展板"/>

PIR 触发拍照,照片直接推送到私人 Telegram 机器人——无需云账号、无需订阅。
- **核心功能**:PIR 触发拍照、Telegram Bot API 集成、远程控制闪光灯/输出、按需请求传感器读数。
- **亮点**:自带定制 PCB 扩展板设计(含 Gerber 文件);来自 Random Nerd Tutorials,是网上被复刻最多的 ESP32-CAM 项目之一。

### [热成像相机(MLX90640 + ESP32)](https://github.com/jamesdanielv/thermal_cam_mlx90640)
<img src="https://raw.githubusercontent.com/jamesdanielv/thermal_cam_mlx90640/master/IMG_6103.png" width="480" alt="基于 ESP32 的 MLX90640 热成像相机"/>

一颗 $60 的热成像阵列传感器 + ESP32,变成口袋热像仪——寻找隐藏热源、过热电子元件或保温漏点。
- **核心功能**:I²C 接口的 32×24 像素热电堆阵列、实时可视化、校准读数。
- **亮点**:接线参考直接可用;Adafruit 和 SparkFun 都维护了兼容驱动库,想做得更精致可以直接套用。

### [Retro-Go](https://github.com/ducalex/retro-go) *(彩蛋项目——与安全无关,纯娱乐)*
<img src="https://raw.githubusercontent.com/ducalex/retro-go/master/assets/retro-go-preview.jpg" width="480" alt="Retro-Go 模拟器预览"/>

不是每个 ESP32 项目都得是攻击工具——用一颗硬币大小、电池供电的掌机玩 Game Boy、NES、SMS 和 Game Gear 游戏。
- **核心功能**:多平台模拟(GB/GBC/NES/SMS/PCE/MSX)、内置 ROM 浏览器/启动器、即时存档。
- **亮点**:ODROID-GO 类 ESP32 掌机的事实标准固件;GPLv2 协议开源。

---

## 一、追踪、雷达与物理门禁

| # | 项目 | 开源地址 | 核心功能 |
|---|------|----------|----------|
| 1 | Wi-Fi Radar | [espressif/esp-csi](https://github.com/espressif/esp-csi) | 基于 WiFi CSI 的穿墙移动/存在感知;第三方项目 [heyfinal/wifi-ghost](https://github.com/heyfinal/wifi-ghost) |
| 2 | Satellite Ground Station | [tinygs/tinyGS](https://github.com/tinygs/tinyGS) | 众包式 LoRa 卫星地面站网络 |
| 3 | Free Worldwide GPS | [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) | 借助苹果 Find My 网络追踪,无需 AirTag。省电衍生版:[dchristl/macless-haystack](https://github.com/dchristl/macless-haystack) |
| 4 | Badge Reader Wiretap | [octosavvi/ESPKey](https://github.com/octosavvi/ESPKey) | Wiegand 门禁读卡器窃听/重放/微型门控器 |
| 5 | Magstripe Emulation | [samyk/magspoof](https://github.com/samyk/magspoof) | 无线磁条模拟器(原版基于 ATtiny85,非 ESP32)。相近商业 ESP32 替代版:[ElectronicCats/magspoof](https://github.com/ElectronicCats/magspoof) |
| 6 | Sub-GHz Gate Replay | [cifertech/daeva](https://github.com/cifertech/daeva)、[simondankelmann/Esp32-SubGhz](https://github.com/simondankelmann/Esp32-SubGhz) | 315/433MHz 采集与重放(仅限固定码,滚动码无法重放) |
| 7 | Covert Audio Bug | *未找到单一权威开源仓库* | 概念:ESP32 I2S 麦克风 + WiFi 音频流 |
| 8 | Passive Foot Traffic Sniffer | [jcbhmr/macounter](https://github.com/jcbhmr/macounter)、[ETS-PoliTO/esp32-sniffer](https://github.com/ETS-PoliTO/esp32-sniffer) | 统计 Probe Request MAC 地址以估算人流(现代 MAC 随机化会降低准确度) |
| 9 | Elevator Floor Override | *未找到公开仓库* | 电梯继电器协议因厂商/型号差异极大 |
| 10 | NFC/RFID Cloner | [cifertech/ESP32-DIV](https://github.com/cifertech/ESP32-DIV)、[optiv/doppelganger](https://github.com/optiv/doppelganger) | 基于 PN532 的 13.56MHz 高频卡读取/克隆 |

## 二、汽车网络与硬件绕过

| # | 项目 | 开源地址 | 核心功能 |
|---|------|----------|----------|
| 11 | Car Network Injection (TWAI) | [sdp8483/ESP32-Arduino-CAN](https://github.com/sdp8483/ESP32-Arduino-CAN)、[meatpiHQ/wican-fw](https://github.com/meatpiHQ/wican-fw) | 利用 ESP32 内置 TWAI(CAN)控制器注入原始帧 |
| 12 | Digital Dashboard Hijacker | *无专用仓库* | 依赖同款 CAN 库,仪表盘 DBC 协议因车型而异 |
| 13 | Wireless Telemetry Logger | [meatpiHQ/wican-fw](https://github.com/meatpiHQ/wican-fw)、[limiter121/esp32-obd2-emulator](https://github.com/limiter121/esp32-obd2-emulator) | 通过 WiFi 实时读取 OBD-II PID/故障码 |
| 14 | Remote Horn & Light Trigger | *无专用仓库* | 依赖车身控制模块(BCM)的私有协议 |
| 15 | Keyless Entry Sniffer | [cifertech/daeva](https://github.com/cifertech/daeva) 等 Sub-GHz 工具 | 捕获未加密钥匙信号(滚动码钥匙无法被简单重放) |
| 16 | In-Circuit SPI Flash Dumper | [lukepfjo/ESP-SPI-Flasher](https://github.com/lukepfjo/ESP-SPI-Flasher) | 将 ESP8266/ESP32 变为 SPI flash 编程器/转储器 |
| 17 | High-Precision Power Glitcher | [MKesenheimer/fault-injection-library](https://github.com/MKesenheimer/fault-injection-library)(findus)、[unprovable/chipwhisperer](https://github.com/unprovable/chipwhisperer) | 电压故障注入工具链,可用于攻击 ESP32(glitcher 硬件本身是 Pico/ChipWhisperer,非 ESP32) |
| 18 | Smart Lock Jammer | *无公开仓库* | 2.4GHz 主动干扰在大多数国家属于违法行为 |
| 19 | Tamper Switch Logger | *无专用仓库* | 属于通用 GPIO 中断记录逻辑 |
| 20 | Alarm Siren Silencer | [cifertech/daeva](https://github.com/cifertech/daeva) | 433MHz 采集/重放,可用于分析家用报警器射频行为 |

## 三、射频与无线利用

| # | 项目 | 开源地址 | 核心功能 |
|---|------|----------|----------|
| 21 | Device Crasher (SourApple) | [RapierXbox/ESP32-Sour-Apple](https://github.com/RapierXbox/ESP32-Sour-Apple) | BLE 弹窗洪泛攻击 iOS 设备(据报道 iOS 17.3+ 后效果减弱) |
| 22 | Wi-Fi Handshake Sniffer | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | WPA2 四次握手捕获——见[精选项目](#-精选重点项目) |
| 23 | Rogue Captive Portal (Evil Portal) | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) + 模板库 [kleo/evilportals](https://github.com/kleo/evilportals) | 伪造公共 WiFi 登录门户 |
| 24 | Wi-Fi Deauthentication | [spacehuhn/esp8266_deauther](https://github.com/spacehuhn/esp8266_deauther)(原版)、ESP32 版整合进 [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | 802.11 管理帧去认证攻击 |
| 25 | Karma AP Spoofer | [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) | AP/Probe 响应相关模块(具体"Karma"命名功能请以最新 wiki 为准) |
| 26 | Direct FM Radio Broadcast | [Alexxdal/ESP32FMRadio](https://github.com/Alexxdal/ESP32FMRadio) | 利用 APLL 通过单个 GPIO/I2S MCLK 引脚输出 FM 载波(不支持 RDS) |
| 27 | BLE Proximity Beacon Spoofer | [tobozo/ESP32-BLEBeaconSpam](https://github.com/tobozo/ESP32-BLEBeaconSpam) | 批量伪造 iBeacon 广播 |
| 28 | Wi-Fi Packet Monitor | [ETS-PoliTO/esp32-sniffer](https://github.com/ETS-PoliTO/esp32-sniffer)、[jcbhmr/macounter](https://github.com/jcbhmr/macounter) | 混杂模式帧嗅探用于人流统计 |
| 29 | Smart Meter RF Sniffer | [NorthernMan54/rtl_433_ESP](https://github.com/NorthernMan54/rtl_433_ESP)、[genestealer/everblu-meters-esp8266-improved](https://github.com/genestealer/everblu-meters-esp8266-improved) | rtl_433 解码器移植到 ESP32+CC1101/SX127x;EverBlu 水/燃气表专用读取器 |
| 30 | Universal Infrared Blaster | [pedrominatel/tv-b-gone](https://components.espressif.com/components/pedrominatel/tv-b-gone)(ESP-IDF 组件,属于 Bruce 固件一部分) | TV-B-Gone 风格的关机码扫描 |

## 四、按键注入与渗透测试

| # | 项目 | 开源地址 | 核心功能 |
|---|------|----------|----------|
| 31 | Wireless Keystroke Injector | [T-vK/ESP32-BLE-Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard) | BLE HID 键盘模拟 |
| 32 | Wired BadUSB (ESP32-S2/S3) | [CapibaraZero/DuckyESP](https://github.com/CapibaraZero/DuckyESP)、[i-am-shodan/USBArmyKnife](https://github.com/i-am-shodan/USBArmyKnife) | 原生 USB HID 执行 DuckyScript 攻击脚本 |
| 33 | In-Line Hardware Keylogger | [therealdreg/okhi](https://github.com/therealdreg/okhi)、[Itsmmdoha/duckLogger](https://github.com/Itsmmdoha/duckLogger)、[alpsayin/keyboard-interceptor-micropython](https://github.com/alpsayin/keyboard-interceptor-micropython) | USB/PS2 键盘透传 + WiFi 外传 |
| 34 | USB Mouse Jiggler | [espressif/esp-iot-solution](https://github.com/espressif/esp-iot-solution)(usb_hid_device 示例) | 原生 USB HID 鼠标移动循环,防止锁屏 |
| 35 | Web-Controlled Rubber Ducky | [spacehuhntech/WiFiDuck](https://github.com/spacehuhntech/WiFiDuck) | 见[精选项目](#-精选重点项目) |
| 36 | Citywide Wardriving Rig | [dkyazzentwatwa/esp32-gps-wifi-wigle](https://github.com/dkyazzentwatwa/esp32-gps-wifi-wigle)、[JosephHewitt/wardriver_rev3](https://github.com/JosephHewitt/wardriver_rev3) | 见[精选项目](#-精选重点项目) |
| 37 | DNS Poisoner | [espressif/esp-protocols](https://github.com/espressif/esp-protocols)(dns_server 组件)、[Jael-G/CAT-tive-Portal](https://github.com/Jael-G/CAT-tive-Portal) | 局域网 DNS 劫持跳转到自定义页面 |
| 38 | Micro Hardware Firewall | [yippiez/esp-netfilter](https://github.com/yippiez/esp-netfilter)、[martin-ger/esp32_nat_router](https://github.com/martin-ger/esp32_nat_router)(内置 ACL) | 跨接口数据包阻断/过滤——见[精选项目](#-精选重点项目) |
| 39 | Wi-Fi Range Extender & NAT Router | [martin-ger/esp32_nat_router](https://github.com/martin-ger/esp32_nat_router) | 见[精选项目](#-精选重点项目) |
| 40 | Battery-Powered Tor Proxy | [briand-hub/toresp32](https://github.com/briand-hub/toresp32) | ESP32 上运行 Tor 客户端/代理(2021 年后未再维护) |

## 五、离网通信、物理与隐蔽工具

| # | 项目 | 开源地址 | 核心功能 |
|---|------|----------|----------|
| 41 | Off-Grid Text Communicator | [meshtastic/firmware](https://github.com/meshtastic/firmware) | 加密 LoRa 网状文本通信,无需基站,覆盖数公里 |
| 42 | NOAA Weather Satellite Decoder | 还没有"一步到位"的 ESP32 解码器,但 [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr) 已经能让 ESP32 自己变成覆盖 100–6000MHz(含 137MHz APT 频段)的纯接收 SDR 前端;解码仍需浏览器查看器或 GNU Radio 在端外完成。软件解码器:[martinber/noaa-apt](https://github.com/martinber/noaa-apt) | 详见[第三方相关仓库](#第三方相关仓库) |
| 43 | APRS Ham Radio Tracker | [lora-aprs/LoRa_APRS_Tracker](https://github.com/lora-aprs/LoRa_APRS_Tracker) | 见[精选项目](#-精选重点项目) |
| 44 | Disaster Mesh Emergency Beacon | [meshtastic/firmware](https://github.com/meshtastic/firmware)、[Call-for-Code/ClusterDuck-Protocol](https://github.com/Call-for-Code/ClusterDuck-Protocol)、[sudomesh/disaster-radio](https://github.com/sudomesh/disaster-radio) | ClusterDuck Protocol(IBM Call for Code 孵化)专为灾难应急 Mesh + Captive Portal SOS 门户设计 |
| 45 | Silent Ultrasonic Mic Commander | [USSLab/DolphinAttack](https://github.com/USSLab/DolphinAttack) | DolphinAttack 论文官方代码(非 ESP32 原生,2021 年后未维护) |
| 46 | Laser Audio Listener | *未找到公开仓库* | 光学/模拟电路(激光+光电二极管);未发现 ESP32 固件实现,参考 [ECE4760 项目](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2012/jdk244_bds88/jdk244_bds88/) |
| 47 | Motion-Activated Spycam | [RuiSantosdotme/ESP32-CAM-Shield-Telegram](https://github.com/RuiSantosdotme/ESP32-CAM-Shield-Telegram)、[m3rcurylake/telecam](https://github.com/m3rcurylake/telecam) | 见[精选项目](#-精选重点项目) |
| 48 | Thermal Imaging Camera | [linkineo/REDar](https://github.com/linkineo/REDar)、[jamesdanielv/thermal_cam_mlx90640](https://github.com/jamesdanielv/thermal_cam_mlx90640) | 见[精选项目](#-精选重点项目) |
| 49 | SSDP & UPnP Scanner | [yellobyte/SoapESP32](https://github.com/yellobyte/SoapESP32)、[luc-github/ESP32SSDP](https://github.com/luc-github/ESP32SSDP) | DLNA/UPnP 媒体服务器发现与浏览 |
| 50 | Battery-Powered Retro Game Console | [ducalex/retro-go](https://github.com/ducalex/retro-go) | 见[精选项目](#-精选重点项目) |

---

## 未找到开源项目的条目

以下几条在 GitHub 公开检索范围内**没有成熟、可复用的开源项目**,原因各不相同:

| # | 条目 | 无项目的原因 |
|---|------|--------------|
| 9 | Elevator Floor Override(电梯楼层绕过) | 继电器协议因厂商/型号差异极大,无公开统一标准 |
| 12 | Digital Dashboard Hijacker(仪表盘劫持) | 依赖具体车型的 CAN DBC 定义 |
| 14 | Remote Horn & Light Trigger(远程喇叭/灯光触发) | 依赖车身控制模块(BCM)的私有协议 |
| 18 | Smart Lock Jammer(智能锁干扰器) | 主动 2.4GHz 干扰在大多数国家违法 |
| 19 | Tamper Switch Bypass Logger(防拆开关绕过记录器) | 过于通用(普通 GPIO 中断记录),未形成独立命名项目 |
| 42 | NOAA Weather Satellite Decoder(气象卫星解码) | *已部分解决* —— [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr)(2026年12月发布)利用 ESP32 射频模块里一条未公开的调试路径直接采集原始 I/Q,让一颗普通 ESP32 自己就能当 SDR 前端;完整 APT 解码仍需配套软件完成 |
| 46 | Laser Audio Listener(激光窃听器) | 纯模拟/光学电路,未发现任何 ESP32 固件实现 |

如果你知道能填补上述空白的项目,欢迎提交 PR!

---

## 第三方相关仓库

另外三个不太好归到清单某一条里、但值得单独认识的 ESP32 项目——都已逐个核实过仓库内容。

### [ESP32 iPhone Agent](https://github.com/onehumanbeing/esp32-iphone-agent)
<img src="https://raw.githubusercontent.com/onehumanbeing/esp32-iphone-agent/main/docs/images/demo.gif" width="260" alt="ESP32 iPhone Agent 无人值守完成 Duolingo 课程"/>

一个能操作**真实、未越狱 iPhone** 的 AI Agent——不需要越狱、不需要 Mac、不需要 Xcode。一块约 $7 的 ESP32-S3 板子就是它的"眼睛"(通过 AirPlay/H.264 读取屏幕画面)和"手"(通过 USB 或蓝牙 HID、借助辅助触控发送点击/滑动)。
- **核心功能**:基于 WiFi 的 AirPlay 屏幕捕获、USB/BLE HID 输入注入、板载视觉定位模型(开源权重 `Manina-4B-HD-1.0`)负责定位 UI 元素并规划动作、支持步骤录制/回放,兼容 iOS 16.4+ 和 Android 6.0+。
- **亮点**:MIT 协议开源;被 Hackaday、Digital Trends 等媒体报道过;上方动图展示的是 Agent 以 8 倍速、全程无人干预完成一节 Duolingo 课程。

### [ESP32 eUICC](https://github.com/cyyself/esp32-euicc)
<img src="https://raw.githubusercontent.com/cyyself/esp32-euicc/master/docs/images/esp32-euicc-nekokolpa2.jpg" width="320" alt="ESP32-S3 接到 SIM 卡座,通过 NekokoLPA2 蓝牙管理"/>

把 ESP32-S3 变成一张**消费级 eUICC**(符合 GSMA SGP.22 v2.2.2 规范)——接到手机的 SIM 触点上,任意一个 LPA 客户端都能像操作真实 eSIM 芯片一样,从 SM-DP+ 下载、启用、删除套餐。
- **核心功能**:完整 ISO 7816-3 智能卡接口、支持 USIM/ISIM/CSIM、远程 SIM 配置(套餐下载、SCP03t、通过 SMS-PP 的 OTA)、可同时通过 SIM 触点、USB CCID、蓝牙 LE(兼容 NekokoLPA2、BLE-eSIM、9eSIM)三种方式管理。
- **亮点**:自带公开的 GSMA SGP.26 测试证书,可安全实验;Rust `no_std` 核心代码同时服务于固件和主机端 Python 测试套件;可选的 Java Card Applet 运行时支持。

### [ESP-SDR(ESPARGOS)](https://github.com/ESPARGOS/esp-sdr)
<img src="https://raw.githubusercontent.com/ESPARGOS/esp-web-sdr/main/docs/spectrum-demo.jpg" width="420" alt="ESP-WebSDR 浏览器实时频谱与瀑布图"/>

把**一颗普通 ESP32 自带的** WiFi/蓝牙射频模块,直接变成一台纯接收软件定义无线电(SDR)——不需要额外的 SDR 硬件。
- **核心功能**:通过一条绕过固定功能 WiFi 调制解调器的未公开调试路径,直接采集原始 I/Q 数据;可调谐范围 100–6000MHz(PLL 锁定范围主要在 2.4/5GHz 附近);支持片上 FFT 频谱模式;配套浏览器端刷机工具和实时瀑布图查看器([ESP-WebSDR](https://github.com/ESPARGOS/esp-web-sdr),见上方截图),基于 WebSerial/WebUSB,在 Android 上用 Chrome 也能跑。
- **亮点**:几乎支持全系列 ESP32 芯片(原版 ESP32 到 C2/C3/C5/C6/C61/H2/S2/S3);如果要持续串流进 Gqrx/GNU Radio,可配合 [SoapyESPSDR](https://github.com/ESPARGOS/SoapyESPSDR) 使用;与上方条目 **#1**(WiFi CSI 感知)和 **#42**(卫星/APT 接收)直接相关——详见该条目更新后的备注。

---

## 贡献指南

欢迎提交 PR!请注意:
1. 只收录真正能在 ESP32/ESP32-S2/S3/C3/C5/C6 硬件上运行的项目。
2. 确认仓库链接有效且仍在维护(或明确标注已归档/停止维护)。
3. 补充一行简洁的"核心功能"描述,不要营销式套话。
4. 精选项目区的截图只接受**直接来自上游仓库**的图片链接(链接到 raw 文件,不要二次上传)。

## 许可证

本清单以 [CC0](https://creativecommons.org/publicdomain/zero/1.0/) 协议发布,进入公共领域。所收录项目各自保留原有许可证,使用前请逐一查阅。
