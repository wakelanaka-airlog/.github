# Airlog – Home IoT Telemetry

Custom embedded Linux image built with Yocto for a Raspberry Pi 4B running a Qt6 kiosk display,
part of a distributed IoT system with ESP32 firmware (C++/ESP-IDF), MQTT/mTLS,
TimescaleDB and a C++ REST backend.

## Repositories
| Repo | Contents |
|---|---|
| [yocto](https://github.com/wakelanaka-airlog/yocto) | bitbake-setup configuration and meta-airlog layer |
| [dashboard](https://github.com/wakelanaka-airlog/dashboard) | Qt6/QML kiosk application |
| [air-node](https://github.com/wakelanaka-airlog/air-node) | ESP32 firmware for the SCD41 sensor (CO₂, temperature, humidity) |
| [soil-node](https://github.com/wakelanaka-airlog/soil-node) | ESP32 firmware for soil moisture sensing |
| [hub](https://github.com/wakelanaka-airlog/hub) | MQTT broker, TimescaleDB, REST API |
