This page describes the installaton of the Bosch integration.

## Prerequisites

You Home Assistant should have a HACS installed and fully working. Please follow the guide at [HACS](https://hacs.xyz/) for guidance. Manual installation of the integration is possible, but not covered on this page.

The integration is using HTTP and XMPP to connect to the Bosch gateway. Please ensure that your network has no blocking firewall for XMPP traffic. XMPP uses under normal circumstances port 5222 and or 5223. 

Connection to a CT200 EasyControl requires a password. This needs to be set at the EasyControl App. See details [below](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide#password-in-easycontrol-type-app-ct200)

## Installation steps


## Password in EasyControl type app (CT200)

1. Go to Settings:
[[https://user-images.githubusercontent.com/690510/121515873-f03e9f00-c9ed-11eb-9997-4e228b99abf5.png|width=200px]]
2. Go to Personal
[[https://user-images.githubusercontent.com/690510/121515935-ffbde800-c9ed-11eb-916f-746e498575db.png|width=200px]]
3. Next screen has option to Change your thermostat password.

***
# Older Content



To setup component go to Integration page in Home Assistant, click + to add integration and choose
Bosch thermostat.
[[https://user-images.githubusercontent.com/690510/70213161-00125e80-1739-11ea-8b02-4f411946941d.png|width=300px]]

# First step. Device type.
Choose your device type.
For:
- CT200 - EasyControl,
- NEFIT - NEFIT
- KM200, RC300 etc. - IVT

![image](https://user-images.githubusercontent.com/690510/114990692-10902880-9e99-11eb-91b0-253cc1009817.png)

Choose protocol for IVT - either XMPP or HTTP (HTTP is local).
For rest of devices it's only possible to use XMPP.
Then screen will appear with following inputs:
- SERIAL Number / IP Address
- Access token
- Password

Now you have to find sticker on your KM device (sample sticker below) and put info as follows:
* IP Address -> ip address of your device
* Access token -> password from sticker without dashes (-)


[[https://user-images.githubusercontent.com/690510/63684441-33ba2000-c7fd-11e9-848c-b32c7b505417.png|width=300px]]

* Password -> password you set in application My Mode or similar. For EasyControl look note below. [#password-in-easycontrol-type-app-ct200](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Integrations-config#password-in-easycontrol-type-app-ct200)

# Second step. Areas.

If you want put devices in areas. Wait for about 5 seconds and choose area for gateway. More devices should come up on the screen. Choose areas you want. Click submit.

[[https://user-images.githubusercontent.com/690510/70213857-a4e16b80-173a-11ea-9edf-9783fdb6178c.png|width=300px]]

# Configuration done!

Go to sensors section in Wiki to configure sensors.



---------


