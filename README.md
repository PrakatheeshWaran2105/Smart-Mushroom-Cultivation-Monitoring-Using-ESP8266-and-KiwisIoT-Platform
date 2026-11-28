# Smart-Mushroom-Cultivation-Monitoring-Using-ESP8266-and-KiwisIoT-Platform
IoT-based mushroom cultivation monitoring using NodeMCU ESP8266 and DHT11 temperature and humidity sensor with real-time environmental data monitoring through KiwisIoT.
# Smart-Mushroom-Cultivation-Monitoring-Using-ESP8266-and-KiwisIoT-Platform

IoT-based mushroom cultivation monitoring using NodeMCU ESP8266 and DHT11 temperature and humidity sensor with real-time environmental data monitoring through KiwisIoT.

# Smart-Mushroom-Cultivation-Monitoring-Using-ESP8266-KiwisIoT

IoT-based mushroom cultivation monitoring using NodeMCU ESP8266 and DHT11 sensor to measure temperature and humidity and display real-time cloud data through the KiwisIoT platform.

## About the Project

The Smart Mushroom Cultivation Monitoring System is developed using NodeMCU ESP8266 and a DHT11 temperature and humidity sensor to monitor environmental conditions inside a mushroom cultivation area. The sensor continuously measures the surrounding temperature and humidity levels.

KiwisIoT is integrated for cloud communication and remote monitoring. The ESP8266 connects to Wi-Fi and uses the KiwisIoT Arduino library with `kiwisiot.begin()`, `kiwisiot.run()`, and `kiwisiot.send()` to publish temperature and humidity readings through a configured Topic ID.

The KiwisIoT dashboard displays the received sensor data through configured channels. Channel 0 displays temperature in degrees Celsius, while Channel 1 displays humidity in percentage, allowing users to monitor mushroom cultivation conditions remotely.

## Software Requirements

Arduino IDE

ESP8266 Board Package

DHT Sensor Library

Adafruit Unified Sensor Library

KiwisIoT Arduino Library

KiwisIoT Dashboard

## Hardware Components

NodeMCU ESP8266

DHT11 Temperature and Humidity Sensor

Jumper Wires

Micro-USB Cable

## Circuit Connections

DHT11 Sensor → NodeMCU ESP8266

S → D2

- → GND

+ → 3.3V

## Project Link:https://www.hackster.io/prakatheesh2105/smart-mushroom-cultivation-monitor-using-esp8266-kiwisiot-2fdd7b

## KiwisIoT Platform

https://kiwisiot.in/

## Learn More

Explore KiwisIoT for connecting IoT devices, transmitting environmental sensor data, and monitoring temperature and humidity through its cloud dashboard.

Website: https://kiwisiot.in/
