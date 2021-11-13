This page describes the installaton of the Bosch integration.

## Prerequisites

You Home Assistant should have a HACS installed and fully working. Please follow the guide at [HACS](https://hacs.xyz/) for guidance. Manual installation of the integration is possible, but not covered on this page.

The integration is using HTTP and XMPP to connect to the Bosch gateway. Please ensure that your network has no blocking firewall for XMPP traffic. XMPP uses under normal circumstances port 5222 and or 5223. 

Connection to a CT200 EasyControl requires a password. This needs to be set at the EasyControl App. See details [below](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide#password-in-easycontrol-type-app-ct200)

## Installation steps

Move to Configuration in your Home Assistant sidebar and select Integration:
![Go to HA Configuration](https://user-images.githubusercontent.com/61348455/141642646-51582d64-3ea6-4f76-92d0-5dc9d9c195c4.png)

Use the right lower corner button to add an integration. 

![Add Integration](https://user-images.githubusercontent.com/61348455/141642647-c255d236-03ec-49dd-885d-2a517d248eaa.png)

A search dialog appears that shows all integrations available for your installation. If HACS is working successfully, your should be able to search for Bosch by entering it in the search line.
![Search for Bosch](https://user-images.githubusercontent.com/61348455/141642648-9b8e6b35-2408-45d5-948f-c2ba9e05f888.png)

Select Bosch as integration for installation and click on it. Bosch SHC is the Smart Home Controller and NOT the integration for Buderus, Junkers etc.

![Select Bosch](https://user-images.githubusercontent.com/61348455/141642649-29fab834-28c2-4502-87cf-84f8ca9189bc.png)

After clicking on the integration, you need to select your heating control system. This guide is specific to EasyControl. NEFIT and IVT may differ.

![Select EasyControl](https://user-images.githubusercontent.com/61348455/141642651-1952cc43-2676-4710-b272-cf2218c924ce.png)

You will need to enter the gateway serial number, the token and the EasyControl password now. The device has preset serial number and token. These are printed on the back of the EasyControl and on the little manual provided by Bosch. They look like this: Serial 101042138, Access Code: 7Eq4jClmTLAlfbT6. The EasyControl password is set by you. NOTE: There were reports of issues with passwords longer than 8 letters and with passwords that contained special characters. If the integration does not work, please check the password. 
![Enter credentials](https://user-images.githubusercontent.com/61348455/141642652-96e82c97-73a6-43ee-aa7e-9bff4ab8334a.png)

Be patient now. Your Home Assistant is connecting to the Bosch gateway and fetches the system configuration. This will take more than 10 seconds and should complete within 2 minutes. As a result, the integration will show your setup. Before pressing Finish, you may want to set the Area of the diffent devices. 

In the case below, we have 4 zones or rooms set up. These have Bosch thermostats in each zone. This is equivalent to the rooms setup in the EasyControl app. The other devices are the gateway and the heater itself.

![Detected Bosch devices](https://user-images.githubusercontent.com/61348455/141642653-4c3860ec-d3ca-4b36-ac06-b37ba0a10849.png)

Pressing Finish will show the integrated Bosch heating system and it's entities. The thermostats will show up in your default Lovelace System Overview after a couple of seconds. Be patient again. NOTE: Many entities/sensors are NOT activated. This needs to be done next. 

![Installed Bosch integration](https://user-images.githubusercontent.com/61348455/141642655-854d1c4d-df1d-4169-a273-ea4a11cd730f.png)

## EasyControl Serial Number and Token

You will find serial and token on the back of your EasyControl. This sticker shows them as Login Name and Password. 

Do not enter the - in the password. The printed password 7Eq4-jClm-TLAl-fbT6 should be entered as 7Eq4jClmTLAlfbT6.

![EasyControl backside](https://user-images.githubusercontent.com/61348455/141644040-13005492-c34a-4caf-9952-aabafc947351.png)

## Password in EasyControl type app (CT200)

1. Go to Settings:

![Easycontrol App](https://user-images.githubusercontent.com/690510/121515873-f03e9f00-c9ed-11eb-9997-4e228b99abf5.png)

2. Go to Personal

![Easycontrol App](https://user-images.githubusercontent.com/690510/121515935-ffbde800-c9ed-11eb-916f-746e498575db.png)


3. Next screen has option to Change your thermostat password. There were reports of issues with passwords longer than 8 letters and with passwords that contained special characters. If the integration does not work, please check the password. 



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


