In case of issues with the integration a debug log may be helpful to identify the root cause. This should be used in conjunction with a [Raw Scan of Bosch Devices](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Dev-Raw-Scan-for-the-Bosch-Devices).

## Prerequisites
You need to change the configuration.yaml of your Home Assistant installation. This guide uses the offical add-on File Editor to edit the configuration file.

## Step by Step guideance

Use File Editor to navigate to the ``configuration.yaml`` and open it. The file is located in the config folder of your Home Assistant installation.

![Select File editor](https://user-images.githubusercontent.com/61348455/141691885-9dbc71a0-65d6-49a2-9a01-870f0b543e59.png)

Enhance the logger section of the configuration.yaml and add the elements ``homeassistant.components.frontend: debug``, ``custom_components.bosch: debug``, ``bosch_thermostat_http: debug``. For a default HA configuration with no additional configuration, you can add the lines below. 
```
logger:
  default: warning
  logs:
    frontend: debug
    homeassistant.components.frontend: debug
    custom_components.bosch: debug
    bosch_thermostat_http: debug
```
![Add debug logging lines](https://user-images.githubusercontent.com/61348455/141691886-cea2e4f4-fa7d-403a-8f98-1f6d2fbdc680.png)

Restart the Home Assistant core to activate the new settings for the logger. Go to ``Supervisor`` -> ``System`` and restart the Core.

![Restart the core](https://user-images.githubusercontent.com/61348455/141691889-b92ba401-a3ba-4168-886c-70af136b8525.png)

The debug logging will be shown in ``Supervisor`` -> ``System`` by selecting the Log Provider ``Core``.

![Restart the core](https://user-images.githubusercontent.com/61348455/141691891-6039ded0-ddc2-4a37-b4fd-205dea16706e.png)