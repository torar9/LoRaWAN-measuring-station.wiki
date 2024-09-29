# Basic
This repository contains HW schematics and functional SW of measuring station based on Adafruit feather 32u4 dev kit with integrated LoRa transceiver RFM95.
# SW basics
This project is using [arduino-lmic](https://github.com/mcci-catena/arduino-lmic) library for communication over LoRaWAN protocol using [TTN](https://www.thethingsnetwork.org/) (The Things Network) which provides necessary network infrastructure for LoRa IoT devices.

Current project configuration is set to support following modules/sensors: 
* Sensirion SPS30 - Optical air quality sensor, 
* HTU21DF - sensor of temperature and humidity, 
* MAX31865 - high precision resistance to digital convertor for precise measurement of temperature using pt1000 - platinum thermistor.

Following libraries are being used within the project:
* [MCCI LoRaWAN LMIC library](https://github.com/mcci-catena/arduino-lmic)
* [sensirion-sps](https://github.com/Sensirion/arduino-sps)
* [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor)
* [Adafruit HTU21DF](https://github.com/adafruit/Adafruit_HTU21DF_Library)
* [Adafruit MAX31865 (only reference station)](https://github.com/adafruit/Adafruit_MAX31865)

## project build and configuration
This project is using [Platformio](https://platformio.org/). Platformio is an open-source ecosystem for embedded development. You can easily download Platformio as an visual code extension.

You just need to download this repository, extract and import project within visual code:
![image](https://github.com/user-attachments/assets/a1888e10-0a99-450b-a583-b758153f2808)

Add existing project and select folder containing platformio.ini file
![image](https://github.com/user-attachments/assets/6a323187-7153-4d0b-a066-fcf256cf14f6)

Next open project
![image](https://github.com/user-attachments/assets/3e98fc1c-34d5-413e-8e3e-37fdae58cf78)

## Project structure:
* src/config.hpp - contains configurations macros
* src/main.cpp - contains main functionality
* platformio.init - main project configuration, contains library dependencies, compilation flags etc.

![image](https://github.com/user-attachments/assets/b59c28d4-031f-4308-92e7-96e64e18e931)
## Compilation
Measuring station can be compiled as either reference or normal station. Whatever or not reference station is used depends on value of macro REFERENCE found in config.hpp.

Reference station supports only temperature measurement using PT1000. Normal station supports HTU21DF and Sensirion SPS30 but does not support PT1000.

In case of debuging, macro DEBUG shall be enabled for serial output into the console. In case of release binary, this macro should never be enabled.
 
## Behaviour
After powering up the station, void setup() is being called first. In this function modules, sensors and LMIC library including various of callout functions mentioned below.

After setup() function is finished, void loop() is called, this functions contains call to function os_runloop_once(). This function is responsible for activating functionality within the LMIC library.

**NOTE: loop() function shall not contain any heavy logic as LMIC library is very sensitive to timing issues.**

Following callout functions are available:
* void event_callback(void *pUserData, ev_t ev) - This functions is main handler of events including setup for next round of transimision.
* void do_send(osjob_t *j) - Main handler of data transmission to gateway (TX).
* void rx_callback(void *pUserData, u1_t port, const u1_t *pMessage, size_t nMessage) - Main handler of received data (RX) from TTN.
 
# TTN setup
Register/login to [TTN](https://www.thethingsnetwork.org/) and access console. Within the console you need to create new application under which devices will be registered.

## device registration
In order to create new device, you need to manually specify these settings:
NOTE: It is important to select correct bandwidth and LoRaWAN specification. Otherwise end device might not function properly or not at all.

![image](https://github.com/user-attachments/assets/ae54efe8-5d71-4540-ba99-cf7c749acaca)

Advanced settings:

![image](https://github.com/user-attachments/assets/ff9f82c9-b681-4ece-8a82-b9c768a03fdc)

Under advanced settings, ABP activation method needs to be selected together with Class A. 
Also it is recommended to check "skip registration on Join Server" for development purposes.