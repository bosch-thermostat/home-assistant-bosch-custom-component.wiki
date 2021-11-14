DRAFT


In case of issues with the integration a debug log may be helpful to identify the root cause. This should ne used in conjunction with a raw scan of the Bosch devices.

## Prerequisites
You need to change the configuration.yaml of your Home Assistant installation. You may use the offical addd-on File Editor which is used for this guide.

## Step by Step guideance

Use File Editor to navigate to the configuration.yaml and open it. The file is located in the config folder of your Home Assistant installation.

add these lines
logger:
  default: warning
  logs:
    frontend: debug
    homeassistant.components.frontend: debug
    custom_components.bosch: debug
    bosch_thermostat_http: debug