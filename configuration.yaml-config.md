To configure bosch following config is required.

```
bosch:
  - address: <IP ADDRESS>
    password: "YOUR GATEWAY PASSWORD"
    access_token: "Access key to your gateway"
    sensors:
      - hotWater_t2
```

## CONFIGURATION VARIABLES

### host
(string)(Required)

The ip address of Bosch gateway.

### password
(string)(Required)
password to your gateway which you created.

### access_token
(string)(Required)
Access token from sticker at your gateway.

### sensors
(list) Optional
Sensor you want to include. List of sensors vary for different devices.
Below table show what is available for you. Copy value from Sensor name column.
It's up to you how many sensors you include in list, but too many might break connection between HA and your gateway after sometime (especially if you are using Android app as well). It's hard to say specific amount of sensor is safe to include.
I'm always testing on 10 sensors.

| Sensor description              | Sensor name        | RC300 series | default |
|---------------------------------|--------------------|--------------|---------|
|  Outdoor temperature            | outdoor_t1         | Yes          | Yes     |
|  Hotwater temp                  | hotWater_t2        | Yes          | Yes     |
|  Supply temp setpoint           | supply_t1_setpoint | Yes          | Yes     |
|  Actual supply temp             | supply_t1          | Yes          | Yes     |
|  Return temp                    | return             | Yes          | Yes     |
|  Health status                  | healthStatus       | Yes          | Yes     |
|  Actual Power                   | actualPower        | Yes          | Yes     |
|  Actual modulation              | actualModulation   | Yes          | Yes     |
|  Actual heating pump modulation | CHpumpModulation   | Yes          | Yes     |
|  Total system uptime mins       | totalSystem        | Yes          | Yes     |
|  Energy consumption             | energyConsumption  | Yes          | NO      |
|  Start time                     | startDateTime      | Yes          | NO      |
|  System pressure                | systemPressure     | Yes          | Yes     |