My own House Alarm.

Needed:
* Keypads (to arm and disarm the alarm)
* Sensors (door, motion)
* Sirens (to sound the alarm if needed)
* Zigbee2MQTT dongle (to communicate with the Keypads and the sirens)

Software:
* Home Automation (HA)
* Node-red
* Zigbee2MQTT

Variables:
Create 4 'Helpers' in HA as shown on the image below:
![](https://github.com/ikke-zelf/HuizeKuip/blob/main/helpers_alarm.png)
The input_boolean Helpers will be triggered by the actual sensors placed in the house.
The status of the boolean helpers will be controlled by automations.
eg the door detection automation is configured as follow:
`alias: Detectie deuren
description: ''
trigger:
  - type: opened
    platform: device
    device_id: 6241af293809d75e976c83b506dc9db8
    entity_id: binary_sensor.d_achterdeur
    domain: binary_sensor
  - type: opened
    platform: device
    device_id: 0a3c98709811f4a666aa98c1dd1a8f80
    entity_id: binary_sensor.d_garagedeur
    domain: binary_sensor
  - type: opened
    platform: device
    device_id: 8eead3ab31566b4fb41ce3e97d9294b7
    entity_id: binary_sensor.d_zijdeur
    domain: binary_sensor
  - type: opened
    platform: device
    device_id: c6a618ee1f9561644a262b90cf5b0f13
    entity_id: binary_sensor.d_voordeur
    domain: binary_sensor
condition: []
action:
  - service: input_boolean.turn_on
    target:
      entity_id: input_boolean.detectie_deuren
mode: parallel
max: 10
`

to clear the door detection helper the following automation is created:
`alias: clear Detectie deuren
description: ''
trigger:
  - type: not_opened
    platform: device
    device_id: 6241af293809d75e976c83b506dc9db8
    entity_id: binary_sensor.d_achterdeur
    domain: binary_sensor
  - type: not_opened
    platform: device
    device_id: 0a3c98709811f4a666aa98c1dd1a8f80
    entity_id: binary_sensor.d_garagedeur
    domain: binary_sensor
  - type: not_opened
    platform: device
    device_id: 8eead3ab31566b4fb41ce3e97d9294b7
    entity_id: binary_sensor.d_zijdeur
    domain: binary_sensor
  - type: not_opened
    platform: device
    device_id: c6a618ee1f9561644a262b90cf5b0f13
    entity_id: binary_sensor.d_voordeur
    domain: binary_sensor
condition:
  - type: is_not_open
    condition: device
    device_id: 0a3c98709811f4a666aa98c1dd1a8f80
    entity_id: binary_sensor.d_garagedeur
    domain: binary_sensor
  - type: is_not_open
    condition: device
    device_id: 6241af293809d75e976c83b506dc9db8
    entity_id: binary_sensor.d_achterdeur
    domain: binary_sensor
  - type: is_not_open
    condition: device
    device_id: 8eead3ab31566b4fb41ce3e97d9294b7
    entity_id: binary_sensor.d_zijdeur
    domain: binary_sensor
  - type: is_not_open
    condition: device
    device_id: c6a618ee1f9561644a262b90cf5b0f13
    entity_id: binary_sensor.d_voordeur
    domain: binary_sensor
action:
  - service: input_boolean.turn_off
    target:
      entity_id: input_boolean.detectie_deuren
mode: parallel
max: 10
`
The same applies for the two other helpers.
