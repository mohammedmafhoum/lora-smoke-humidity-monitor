# LoRa Smoke & Humidity Monitor

A wireless IoT monitoring system that detects smoke and measures humidity (and temperature) in a room, then sends the data over LoRa, a long-range, low-power radio technology.

## Why LoRa?

- **Long range:** several kilometers, much farther than Wi-Fi.
- **Very low power:** sensors can run on batteries for a long time.
- **No Wi-Fi or cellular network needed:** perfect for buildings, remote areas or places without Internet.

## Features

- **Smoke detection** with alerts.
- **Humidity and temperature monitoring** of the room.
- **Wireless transmission** of the readings over LoRa to a receiver.
- **Alerts** when a value crosses a dangerous threshold.

## How it works

```
[Smoke sensor] ──┐
                 ├──► [Raspberry Pi – Python] ──► [LoRa module] ~~~ radio ~~~► [LoRa receiver / gateway] ──► [Data + alerts]
[Humidity / temperature sensor] ──┘
```

1. The sensors measure smoke, humidity and temperature.
2. A Python script on the Raspberry Pi reads the values.
3. The values are sent by LoRa radio.
4. The receiver gets the data, shows it and raises an alert if needed.

## Hardware

- Raspberry Pi
- Smoke sensor
- Humidity / temperature sensor
- LoRa module + antenna (915 MHz in North America)

## Software

- Python

## Run it

```bash
git clone https://github.com/mohammedmafhoum/lora-smoke-humidity-monitor.git
cd lora-smoke-humidity-monitor
pip install -r requirements.txt
python sender.py     # on the sensor node
python receiver.py   # on the receiver
```

## Photos

_Add photos of the sensor setup and the received data here._

## My role

I designed and built the whole project myself: the wiring, the sensor code, the LoRa communication and the alerts.

## Context

School project – Computer Engineering Technology, Collège La Cité.
