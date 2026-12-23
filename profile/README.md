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



## Screenshots

**Dashboard** shows one tile per climate station with temperature, CO₂, humidity and online status.

![Dashboard](img/Airlog_dashboard.png)

**History** opens when you tap a tile. It shows a 24H/7D/30D chart per metric with min, max and average.

![History_Co2](img/Airlog_history_co2.png)
![History_Humidity](img/Airlog_history_humidity.png)
![History_Temperature](img/Airlog_history_temperature.png)
