# GSM + GPS on Nano 33 IoT (Arduino)

An Arduino sketch for the **Nano 33 IoT** that reads location from a GPS module and reports it over a GSM module, both on hardware serial.

---

## What it does

Initializes a GPS receiver and a GSM modem over hardware serial (AT commands), reads position, and transmits it — a GPS/GSM tracker built on the Nano 33 IoT.

## Tech stack

| | |
|---|---|
| MCU | Arduino Nano 33 IoT |
| GPS | Module on hardware serial (9600) |
| GSM | Modem on hardware serial, AT commands |

## Project structure

```
GSM_GPS_Nano_33_iot.ino   GPS read → GSM reporting (hardware serial)
```

## Getting started

1. Open in Arduino IDE; select the Nano 33 IoT board.
2. Wire GPS and GSM to the serial pins and upload.

---

© MwarandusLab. All rights reserved.
