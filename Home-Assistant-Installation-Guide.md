This page describes the installation of the Bosch integration.

## Prerequisites

You Home Assistant should have a HACS installed and fully working. Please follow the guide at [HACS](https://hacs.xyz/) for guidance. Manual installation of the integration is possible, but not covered on this page.

The integration is using HTTP and XMPP to connect to the Bosch gateway. XMPP uses uport 5222 and 5223. HTTP communication requires port 80. Please ensure that your network has no blocking firewall for XMPP traffic. 

Connection to a CT200 EasyControl requires a credentials. The gateway serial number and token are on the back of the [device](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide#easycontrol-serial-number-and-token) or on a separate sticker.  The password needs to be set at the [EasyControl App](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide#password-in-easycontrol-type-app-ct200)

## Installation steps

### Download the repository of the Bosch integration in HACS

In order to add the Bosch integration to HA via HACS, you need to download the repository. Go to HACS and select Integration. Add the repo by using the Plus button in the right lower corner. Search for Bosch and select the right repro (not Bosch SHC or Bosch Indego Mower).

![Add repo](https://user-images.githubusercontent.com/61348455/146353616-a8be0ce2-ff96-41bd-bee5-2e3bf8957421.png)

Download the repository and restart Home Assistant.

![Download repository](https://user-images.githubusercontent.com/61348455/146354235-3ba34b74-e979-4ffb-b0f0-589789cbe618.png)

You need to reboot HA core to make the newly downloaded repro available in HA. 

Note that in a fresh install the HACS add on needs some time to collect all repos. You can check the [HACS status](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide#HACS-Repository-Status) by using About.
. 

### Add Integration to Home Assistant

Move to Configuration in your Home Assistant sidebar and select Integration:

![Go to HA Configuration](https://user-images.githubusercontent.com/61348455/146355118-83245bdf-ba17-4d59-a71f-5a251f4c14a2.png)

Use the right lower corner button to add an integration. 

![Add Integration](https://user-images.githubusercontent.com/61348455/141642647-c255d236-03ec-49dd-885d-2a517d248eaa.png)

### Search Bosch Integration
A search dialog appears that shows all integrations available for your installation. If HACS is working successfully, your should be able to search for Bosch by entering it in the search line. 

![Search for Bosch](https://user-images.githubusercontent.com/61348455/141642648-9b8e6b35-2408-45d5-948f-c2ba9e05f888.png)

### Install integration
Select Bosch as integration for installation and click on it. Bosch SHC is the Smart Home Controller and NOT the integration for Buderus, Junkers etc. 

NOTE: In case you only get the Bosch SHC as search result, please restart your HA installation and clear the browser cache.

![Select Bosch](https://user-images.githubusercontent.com/61348455/146355123-d90700b7-f63d-4047-8e46-08246f800b97.png)

After clicking on the integration, you need to select your heating control system. 

### Configuration of an Easycontrol Device

For EasyControl CT200 select the respective button: 

![Select EasyControl](https://user-images.githubusercontent.com/61348455/141642651-1952cc43-2676-4710-b272-cf2218c924ce.png)

### Enter Credentials for EasyControl CT200

You will need to enter the gateway serial number, the token and the EasyControl password now. The device has preset serial number and token. These are printed on the back of the EasyControl and on the little manual provided by Bosch. They look like this: Serial 101042138, Access Code: 7Eq4jClmTLAlfbT6. The EasyControl password is set by you in the App on your Smartphone. NOTE: There were reports of issues with passwords longer than 8 letters and with passwords that contained special characters. If the integration does not work, please check the password.

![Enter credentials](https://user-images.githubusercontent.com/61348455/141642652-96e82c97-73a6-43ee-aa7e-9bff4ab8334a.png)

### Configuration of an IVT Device

For devices like Bosch CS7001i, Buderus KM50, KM100 or KM200 please select IVT.

![Select IVT](https://user-images.githubusercontent.com/92332711/186891682-1620a205-84f2-4478-9d9c-5b46e4c76a17.png)

IVT devices use HTTP as network protocol.

![Select protocol](https://user-images.githubusercontent.com/92332711/186891747-4e6d6971-3502-4673-a0ba-3ee11fe25d3f.png)

The IP address of the IVT device needs to be found in your router.

### Enter Credentials for IVT

For the IVT you must enter the IP-address of the gateway, the device access token and the device password. Please find the IP address for your device in your network router.

> **The device password is not an account password.** It is not your SingleKey ID, and it is not your MyBuderus / Bosch Home Comfort account password. On Buderus gateways it is also frequently *not* set by the app that prompts you for it — see [Setting the device password on Buderus gateways](#setting-the-device-password-on-buderus-gateways-km100-km200) if setup fails with a decryption error.

![IVT Configuration](https://user-images.githubusercontent.com/92332711/186892046-31958418-0086-4f48-9008-8ca3f9d3a1f1.png)

The access token for the device is found on a sticker attached to your IVT. It is listed on the sticker as password. 

![IVT Password](https://user-images.githubusercontent.com/92332711/186892422-7eef0633-86b5-4d2a-a248-e641d1f16f14.png)


### Collect and Set System Configuration
Be patient now. Your Home Assistant is connecting to the Bosch gateway and fetches the system configuration. This will take more than 10 seconds and should complete within 2 minutes. As a result, the integration will show your setup. Before pressing Finish, you may want to set the Area of the different devices. 

In the case below, we have 4 zones or rooms set up. These have Bosch thermostats in each zone. This is equivalent to the rooms setup in the EasyControl app. The other devices are the gateway and the heater itself.

![Detected Bosch devices](https://user-images.githubusercontent.com/61348455/141642653-4c3860ec-d3ca-4b36-ac06-b37ba0a10849.png)

### Complete Installation
Pressing Finish will show the integrated Bosch heating system and it's entities. The thermostats will show up in your default Lovelace System Overview after a couple of seconds. Be patient again. NOTE: Many entities/sensors are NOT activated. This needs to be done next. 

![Installed Bosch integration](https://user-images.githubusercontent.com/61348455/141642655-854d1c4d-df1d-4169-a273-ea4a11cd730f.png)


## Additional details

### EasyControl Serial Number and Token

You will find serial and token on the back of your EasyControl. This sticker shows them as Login Name and Password. 

Do not enter the - in the password. The printed password 7Eq4-jClm-TLAl-fbT6 should be entered as 7Eq4jClmTLAlfbT6.

![EasyControl backside](https://user-images.githubusercontent.com/61348455/141644040-13005492-c34a-4caf-9952-aabafc947351.png)

### Password in EasyControl type app (CT200)

1. Go to Settings:

![Easycontrol App](https://user-images.githubusercontent.com/690510/121515873-f03e9f00-c9ed-11eb-9997-4e228b99abf5.png)

2. Go to Personal

![Easycontrol App](https://user-images.githubusercontent.com/690510/121515935-ffbde800-c9ed-11eb-916f-746e498575db.png)


3. Next screen has option to Change your thermostat password. There were reports of issues with passwords longer than 8 letters and with passwords that contained special characters. If the integration does not work, please check the password. 

### Setting the device password on Buderus gateways (KM100, KM200)

If setup fails with a decryption error such as:

```
Wrong IP or credentials at <IP> - Unable to decrypt: 'utf-8' codec can't decode byte 0x82 in position 1: invalid start byte
```

then the most likely cause is that **the device password was never actually set on the gateway**, even though an app asked you to set one.

**Why this happens.** The **MyBuderus** app pairs with the gateway using its QR code, which
carries the ID and access token. It does not need the device password at all — but it still
prompts you for one, and does not write it to the gateway. Resetting the password at the
boiler control panel can look the same way: the reset option disappears afterwards, which
reads as success. In both cases the gateway ends up with no usable password, while you
believe one is set.

The separate **Buderus MyDevice** app connects to the gateway locally, so it genuinely needs
the password — and setting it there does write it to the gateway.

**How to fix it**

1. Install the **Buderus MyDevice** app. This is a different app from MyBuderus.
2. Add the gateway by scanning its QR code.
3. Set the device password when prompted. The app will say it is rewriting or resetting it.
4. Choose the local-only connection option if offered.
5. Verify from any computer on the same network before retrying in Home Assistant:

```
pip install bosch-thermostat-client
bosch_cli query --host <gateway IP> --token <access token without dashes> --password <password> --protocol HTTP --device ivt -p /gateway/uuid
```

If this returns the gateway UUID, the password is set correctly and Home Assistant will
accept it too.

**Notes**

- Keep the password simple. There are reports of failures with passwords longer than 8
  characters and with passwords containing special characters.
- The access token is the value printed on the gateway sticker as *password*, entered
  without the dashes.
- Re-pairing successfully in the MyBuderus app does **not** confirm the password is correct,
  since that app never uses it. Only a local check, such as the command above or the
  MyDevice app, confirms it.

Thanks to @starenchanter, @malkie-hass and @luhema for tracking this down in
[#548](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/issues/548).

### HACS Repository Status

You can check the status of the HACS installation by selecting About in HACS. It should show more that 900 repos. If this is not the case, you need to check the HACS installation.

![HACS About](https://user-images.githubusercontent.com/61348455/146352621-ed5a66cd-6727-469e-b98d-e583861a3e97.png)


