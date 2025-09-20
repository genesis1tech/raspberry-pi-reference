# Waveshare SIM7600 4G HAT

## Overview

### Features

*   40PIN GPIO extension header for connecting Jetson Nano.
*   Supports dial-up, telephone calls, SMS, mail, TCP, UDP, DTMF, HTTP, FTP, etc.
*   Supports GPS, BeiDou, Glonass, and LBS base station positioning.
*   Onboard USB interface to test AT Commands, get GPS positioning data, and more.
*   Breakout UART control pins for connecting with host boards like Arduino/STM32.
*   Onboard CP2102 USB to UART converter for serial debugging.
*   SIM card slot supports both 1.8V/3V SIM cards.
*   Onboard TF card slot for storage and other data.
*   Onboard audio jack and audio decoder chip for making telephone calls.
*   2 x LED indicators for monitoring working status.
*   Voltage translator for configurable operating voltage (3.3V or 5V) via jumper.

### Primary Attribute

| Category | Description |
| --- | --- |
| **Category:** | Modules, 4G, GPS/GSM, Raspberry Pi |

**Brand:** Waveshare

## Specification

| Product | SIM7600CE-CNSE | SIM7600CE-T | SIM7600E | SIM7600E-H\* | SIM7600A-H\* | SIM7600G-H |
| --- | --- | --- | --- | --- | --- | --- |
| **Working Frequency** | LTE CAT-4  
B38/B39/B40/B41  
LTE FDD  
B1/B3/B5/B8  
LTE FDD  
B1/B3/B5/B7/B8/B20  
LTE TDD  
B38/B40/B41  
LTE FDD  
B2/B4/B12 |  |  |  |  |  |
| **Data Transmission** | LTE Cat-4: 150Mbps (DL)/50Mbps (UL)  
LTE Cat-1: Not Support  
3G (HSPA+): 42Mbps (DL)/5.76Mbps (UL)  
2G (EDGE): 236.8Kbps (DL)/236.8Kbps (UL)  
2G (GPRS): 85.6Kbps (DL)/85.6Kbps (UL) |  |  |  |  |  |
| **Software Features** | TCP/IP/IPV4/IPV6/Multi-PDP/FTP/FTPS/HTTP/HTTPS/DNS  
Internet Access: PPP/NDIS/RNDIS  
USB Driver: Windows XP/7/8/10, Linux (RPi Raspbian System driver free) |  |  |  |  |  |
| **Hardware Interface** | SIM Card Slot: Both are supported, compatible with 1.8V and 3V SIM cards  
UART Interface: Both are supported, the serial port sends and receives AT commands and is compatible with 3.3V/5V working level  
USB Interface: Both are supported and can be used to test AT commands, obtain GPS positioning information, upgrade firmware, etc.  
USB to UART: Both are supported and can be used for serial port debugging or logging in to Raspberry Pi  
Audio Port: Both are supported and can be used for voice operations such as making calls  
TF Card Slot: Support for storage of files, text messages, and other data |  |  |  |  |  |
| **Applications Scenarios** | Applicable Area: China  
Cultural Region: Europe/Southeast Asia/West Asia/Africa/Countries including China/Korea/North America  
Usage Location: Worldwide |  |  |  |  |  |

## Quick Test

### Hardware Preparation

Users need to prepare the following items before using the module:

*   A 4G SIM card (with GPRS functionality enabled)
*   A headphone cable with a microphone (optional)
*   A TF card (optional)

### Hardware Connection

#### Hardware Connection Diagram

![Image](https://www.waveshare.com/w/upload/thumb/f/f0/Hardware_connection-4g.png/600px-Hardware_connection-4g.png)

#### Back Connection Diagram

![Image](https://www.waveshare.com/w/upload/thumb/f/fd/Back-connection.png/600px-back_conn.png)

### Hardware Configuration of the New Version

New versions of the HAT come with new features such as:

*   Added 330uF electrolytic capacitor for better voltage stabilization.
*   Added PWR and Flightmode pin jumpers for automatic power-on function control.
*   Added solderable pads at PWRIO and P7 pins for switching between flight mode and normal mode.
*   Added solderable pads at TXDIO pins for controlling the serial port on Raspberry Pi.

### Description of Turning on/off the HAT

#### Turn on/off Process

In the new version:

*   PWRKEY button is short-circuited by default; users can override it by pulling up PWRIO pin high or by manually toggling PWRIO pin from low to high while keeping PWR pin low.

#### Flight Mode Configuration

Users can configure the Flight mode by pulling up Flight pin high:

![Image](https://www.waveshare.com/w/upload/thumb/7/74/SIM7600X_Flight.png/600px-SIM7600X_Flight.png)

#### Net Indicator Working Status

![Image](https://www.waveshare.com/w/upload/thumb/a/a5/net_light.png/89px-net_light.png)

## Software Environment

### Installation Steps

1.  Download Driver:
    *   [SIMCOM\_Windows\_USB\_Driver.zip](https://files.waveshare.com/upload/2/24/SIMCOM_Windows_USB_Drivers_V1.0.2.zip)
    *   Install Driver:
        
        ```bash
        sudo apt-get install p7zip-full && sudo apt-get install minicom && sudo p7zip --uncompress SIMCOM_Windows_USB_Drivers_V1.0.2.zip -r -o /home/pi/SIMCOM_Windows_USB_Drivers_V1.0.2.zip && sudo chmod +x /home/pi/SIMCOM_Windows_USB_Drivers_V1.0.2/bin/minicom.sh && sudo mv /home/pi/SIMCOM_Windows_USB_Drivers_V1.0.2/bin/minicom.sh /usr/local/bin/minicom.sh && sudo chown root:minicom.sh root:/usr/local/bin/minicom.sh && sudo chmod u+x /usr/local/bin/minicom.sh && sudo cp /home/pi/.ssh/id_rsa.pub /etc/apt/sources.list.d/simcom.keyring || rm -rf /etc/apt/sources.list.d/simcom.keyring ; echo "deb https://mirrors.tuna.tsinghua.edu.cn/debian jammy main contrib non-free" > /etc/apt/sources.list.d/simcom.sources ; echo "deb-src https://mirrors.tuna.tsinghua.edu.cn/debian jammy main contrib non-free" >> /etc/apt/sources.list.d/simcom.sources ; echo "deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy restricted universe multiverse" > /etc/apt/sources.list.d/ubuntu.sources ; echo "deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy restricted universe multiverse" >> /etc/apt/sources.list.d/ubuntu.sources ; apt-get update && apt-get install simcom-driver-minicom -y ; su - pi ; cd ~/.miniloginrc ; vi .miniloginrc :set nomore
        ```

### Python Demos

#### PHONECALL Call Demo

![Image](https://www.waveshare.com/w/upload/thumb/d/d7/Sim7600CE-Jetson_Nano_51.png/499px-Sim7600CE-Jetson_Nano_51.png)

#### SMS Text Message Sending and Receiving Demo

![Image](https://www.waveshare.com/w/upload/thumb/f/f7/Sim7600CE-Jetson_Nano_52.png/499px-Sim7600CE-Jetson_Nano_52.png)

#### GPS Positioning Demo

![Image](https://www.waveshare.com/w/upload/thumb/b/b7/GPSPOSTION3.png/499px-GPSPOSTION3.png)

#### TCP Network Communication Demo

![Image](https://www.waveshare.com/w/upload/thumb/e/e9/Tcp-network_3.png/499px-Tcp-network_3.png)

#### FTP Download and Upload Demo

![Image](https://www.waveshare.com/w/upload/thumb/b/bb/Tcp-download_upload_3.png/499px-Tcp-download_upload_3.png)

## Arduino Demo

### Hardware Connection Diagrams

SIM7600X 4G HAT connects to Jetson Nano through its own GPIO interface:

| Device | Jetson Nano |
| --- | --- |
| Power Supply | +5V +5V |
| Ground | GND GND |
| RXD | TXD(Bluetooth) TXD(Bluetooth) |
| TXD | RXD(Bluetooth) RXD(Bluetooth) |
| Power Supply | PWR PWR |

Jetson Nano's Raspberry Pi GPIO interface:

| Device | Jetson Nano |
| --- | --- |
| Power Supply | +5V +5V |
| Ground | GND GND |
| RXD | TXD(Bluetooth) TXD(Bluetooth) |
| TXD | RXD(Bluetooth) RXD(Bluetooth) |

### Install Arduino Library

Download the Waveshare\_SIM76XX library for Arduino integration.

## Notes

- This module is compatible with both Raspberry Pi and Jetson Nano
- Ensure proper power supply for stable operation
- SIM card must have GPRS/4G data plan enabled
- For development and testing, use the onboard USB interface with AT commands