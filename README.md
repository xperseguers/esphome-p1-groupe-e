![Header image](images/header.jpg)

# esphome-p1-groupe-e

This project provides the instructions to connect your smart meter from
Groupe E to your Home Assistant. There are plenty of tutorials online
but they either are actually too complex, requiring additional electronic
parts such as capacitor, transistor, resistors, ... or lack stripped-down
configuration actually in-use when dealing with a smart meter from Groupe E.


## Hardware

- 1× WeMos D1 Mini TYPE-C ESP8266 ESP-12F
- 1× RJ12 cable

After trials and errors, I found the easiest working tutorial on
https://github.com/Beaky2000/esphome-p1mini:

Use a RJ12 connector and cable (6 wires). You need to keep about 7 cm of cable
(cut it) and uncover the internal wires, keeping about 2 cm of black cable
enclosure.


## Wiring

Wiring is simple. Only five of the pins from the connector are used, the
last one (number 4) is of no use:

<p align="center">
  <img src="images/RJ12-pins.png">
</p>

Connect them to the D1 mini:

<p align="center">
  <img src="images/D1mini-pins.png">
</p>

Optionally, you can use some hot-melt glue and heat shrink tubing to make
the whole more robust.


## Code

```yaml
esphome:
  name: "groupe-e-p1"
  friendly_name: "Groupe E P1"

esp8266:
  board: d1_mini

# Enable logging
logger:

# Enable Home Assistant API
api:
  encryption:
    key: "--redacted--"

ota:
  - platform: esphome
    password: "--redacted--"

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  min_auth_mode: WPA2

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Groupe E P1 Fallback Hotspot"
    password: "--redacted--"

captive_portal:

uart:
  id: uart_dsmr
  rx_pin:
      number: RX
      inverted: true
      mode: INPUT_PULLUP
  baud_rate: 115200
  rx_buffer_size: 1700

dsmr:
  id: dsmr_id
  uart_id: uart_dsmr
  crc_check: true
  max_telegram_length: 1500
  request_pin: D2
  request_interval: 0ms
  receive_timeout: 200ms

#
# List of available sensors and text sensors
#
sensor:
  - platform: dsmr

    # 1.8.1
    energy_delivered_tariff1:
      id: energy_delivered_tariff1
      name: "Énergie soutirée tarif haut"
    # 1.8.2
    energy_delivered_tariff2:
      id: energy_delivered_tariff2
      name: "Énergie soutirée tarif bas"

    # 2.8.1
    energy_returned_tariff1:
      id: energy_returned_tariff1
      name: "Énergie injectée tarif haut"
    # 2.8.2
    energy_returned_tariff2:
      id: energy_returned_tariff2
      name: "Énergie injectée tarif bas"

    # 1.7.0
    #power_delivered:
    #  name: "Puissance soutirée"

    # 2.7.0
    #power_returned:
    #  name: "Puissance injectée"

    # 96.7.21
    electricity_failures:
      name: "Electricity Failures"
    # 96.7.9
    electricity_long_failures:
      name: "Long Electricity Failures"
    
    # 31.7.0
    current_l1:
      id: current_l1
      name: "Courant L1"
    # 51.7.0
    current_l2:
      id: current_l2
      name: "Courant L2"
    # 71.7.0
    current_l3:
      id: current_l3
      name: "Courant L3"

    # 21.7.0
    power_delivered_l1:
      id: power_delivered_l1
      name: "Puissance soutirée L1"
      internal: true
    # 41.7.0
    power_delivered_l2:
      id: power_delivered_l2
      name: "Puissance soutirée L2"
      internal: true
    # 61.7.0
    power_delivered_l3:
      id: power_delivered_l3
      name: "Puissance soutirée L3"
      internal: true

    # 22.7.0
    power_returned_l1:
      id: power_returned_l1
      name: "Puissance injectée L1"
      internal: true
    # 42.7.0
    power_returned_l2:
      id: power_returned_l2
      name: "Puissance injectée L2"
      internal: true
    # 62.7.0
    power_returned_l3:
      id: power_returned_l3
      name: "Puissance injectée L3"
      internal: true

    # 32.7.0
    voltage_l1:
      name: "Voltage L1"
    # 52.7.0
    voltage_l2:
      name: "Voltage L2"
    # 72.7.0
    voltage_l3:
      name: "Voltage L3"

  - platform: combination
    type: sum
    id: current
    name: "Courant"
    sources:
      - source: current_l1
      - source: current_l2
      - source: current_l3

  # 1.8.0
  - platform: combination
    type: sum
    id: energy_delivered
    name: "Énergie soutirée"
    sources:
      - source: energy_delivered_tariff1
      - source: energy_delivered_tariff2

  # 2.8.0
  - platform: combination
    type: sum
    id: energy_returned
    name: "Énergie injectée"
    sources:
      - source: energy_returned_tariff1
      - source: energy_returned_tariff2

  # 1.7.0
  - platform: combination
    type: sum
    id: power_delivered
    name: "Puissance soutirée"
    sources:
      - source: power_delivered_l1
      - source: power_delivered_l2
      - source: power_delivered_l3

  # 2.7.0
  - platform: combination
    type: sum
    id: power_returned
    name: "Puissance injectée"
    sources:
      - source: power_returned_l1
      - source: power_returned_l2
      - source: power_returned_l3

text_sensor:
  - platform: dsmr
    identification:
      name: "DSMR Identification"

    # 1.0.0
    timestamp:
      name: "Telegram Timestamp"

    # 96.14.0
    electricity_tariff:
      name: "Tarif électricité"

    #equipment_id:
    #  name: "Electric Meter Equipment ID. OBIS: 0-0:96.1.1"

    # The (decrypted) unparsed telegram, marked as an internal sensor.
    # Can also be used to trigger an action based on the last values.
    #telegram:
    #  name: "Raw DSMR Telegram"
    #  internal: true
```

**Note:** The sensors which are commented out are working but have been
disabled in my setup as they were of no use.


## Home Assistant

TODO
