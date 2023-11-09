On the board with the ESP32 - besides the OLED display - also two green LEDs* are controlled. These LEDs are already installed on the breakout board from [blinkyparts.com](https://shop.blinkyparts.com/de/OpenDTU/).

* **LED1 (left) for status network**:
  * **Blinking**: WLAN is connected, but NTP and MQTT (if activated) are not connected.
  * **On**: WLAN, NTP and MQTT are connected.
  * **Off**: WLAN is not connected.
* **LED2 (right) for inverter status**:
  * **Blinking**: All inverters are reachable, but are not producing.
  * **On**: All inverters are reachable and producing.
  * **Off**:  At least one inverter is not reachable. Note: Only inverters with polling enabled are considered.

\* Note on hardware:
* LED1 is controlled via pin G25.
* LED2 is controlled via pin G26.

![OpenDTU-LEDs-Platine](https://github.com/tbnobody/OpenDTU/assets/16056973/be07ce2a-2ad1-4392-84fa-65c92e076600)

![OpenDTU-LEDs-Gehäuse-Platine](https://github.com/tbnobody/OpenDTU/assets/16056973/6046524d-551f-4505-a881-794e1e7acfdc)


