Welcome to the home-assistant-bosch-custom-component wiki!

Let's share our knowledge about Bosch component.

Wiki is open so feel free to edit if you know something important.

This component support different IP modules from many brands owned by bosch.
Main brands are Bosch, Buderus, Junkers and Nefit. 

All gateway heater able to communicate via IP and local http connectivity should work.
Pratically, if you are using "Buderus MyDevice" app, "Bosch ProControl" or EasyRemote this component should work.

Others will have to use connection via Xmpp and bosch server. 

Known working devices:

| Type | Brand | Model | Country |
| ---- | ----- | ----- | ---- |
| IVT  | Buderus | KM100 |
| IVT  | Buderus | KM200 |
| IVT | Buderus | RC35 |
| IVT | Bosch | CS7001i | Denmark |
| IVT | IVT| 402| Sweden|
| IVT | Bosch| Compress 4000 2.0 EW| Sweden|
| NEFIT | Junkers | CT100 |
| EASYCONTROL | Bosch | CT200 |
| EASYCONTROL | Bosch | CT200 | France |

Please find some useful documentation within the  wiki

[Installation guide for IVT and Easycontrol](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide)

In case of problems with the integration, please provide trace files of the communication between Home Assistant and the Bosch system. This is also useful for feature requests (e.g. addition of a sensor or control)

[How to create a trace file](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Trace-File-of-Communication-with-Bosch-Device-(Dev-Raw-Scan))

Have fun with your Bosch devices in Home Assistant. 
