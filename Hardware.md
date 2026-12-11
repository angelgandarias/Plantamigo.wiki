# Hardware

Plantamigo uses a **Raspberry Pi 5** with a **Grove Base Hat**. All sensors and actuators are Grove modules, connected to the ports of the hat.

## Parts and connections

| Part | Type | Port on the Grove Base Hat | Code file |
|---|---|---|---|
| Temperature sensor (DHT11) | Digital | D5 | `sensores/temperature.py` |
| Light sensor (Grove Light Sensor v1.2) | Analog | A0 | `sensores/lightSensor.py` |
| Soil moisture sensor 1 | Analog | A2 | `sensores/moisture.py` |
| Soil moisture sensor 2 | Analog | A4 | `sensores/moisture.py` |
| LCD screen 16x2 (JHD1802) | I2C | I2C port | `sensores/LED.py` |
| Buzzer | Digital (PWM) | D22 (GPIO22) | `sensores/buzzer.py` |

## Sensors

- **Temperature (DHT11):** measures the air temperature next to the plant.
- **Light:** measures how much light the plant gets. At night it is not used for alerts.
- **Soil moisture (2 sensors):** they go inside the soil. The app uses the **average** of both. If one fails, it uses the other one.
  - They are read with the ADC of the Grove Base Hat, by **I2C (address 0x08)**.
  - We use A2 and A4 because A0 is used by the light sensor, and each analog port uses two channels.
  - Only the bottom part of the sensor can be wet. Do not water the top part with the electronics.

## Actuators

- **LCD screen:** shows short messages, 16 characters per row. For example: "I'm thirsty! / Please water me" or "I'm watered! / Thank you".
- **Buzzer:** beeps with the alerts and plays songs. The songs are in `sensores/repertorio.py`.

## Types of connection

The project uses the three types of connection of the course:
- **Digital GPIO:** temperature sensor and buzzer.
- **Analog:** light sensor and soil moisture sensors.
- **I2C:** LCD screen and the ADC of the hat (soil moisture).

## Setup on the Raspberry Pi

- Enable **I2C** on the Raspberry Pi.
- Enable the DHT11 overlay (`dtoverlay=dht11`).
- Libraries (in `requirements.txt`): `gpiozero`, `smbus2`, `seeed_dht` and `grove.py`.
- On the Raspberry Pi 5 we use `gpiozero` and the Grove library, because `RPi.GPIO` does not work on the Pi 5.

More details in the [README](https://github.com/angelgandarias/Plantamigo#readme).