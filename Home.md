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
| NEFIT | Junkers | CT100 |
| EASYCONTROL | Bosch | CT200 |




## **Set Up IVT Bosch CS7001i**

If you want to connect your Bosch heat pump to your Home Assistant instanz you have to follow these steps. I  had some issues, I hope this will help you. 

1. At first, follow these guide until step "Install integration"

https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/Home-Assistant-Installation-Guide

2. If you have to choose your heat pump choose: "IVT"

![image](https://user-images.githubusercontent.com/92332711/186891682-1620a205-84f2-4478-9d9c-5b46e4c76a17.png)

3. Next choose HTTP to connect to your heat pump in your local network

![image](https://user-images.githubusercontent.com/92332711/186891747-4e6d6971-3502-4673-a0ba-3ee11fe25d3f.png)

4. You have to login to your heatpump 

IP-Adress: The IP-Adress of your heatpump, you can find it for example in your fritz.box

![image](https://user-images.githubusercontent.com/92332711/186892046-31958418-0086-4f48-9008-8ca3f9d3a1f1.png)

Zugrifsstoken: you have a sticker on your heatpump like this (next screenshot), there you have a password. Use this for "Zugriffstoken" 
Kennwort: It´s YOUR OWN password do you have use in your App "EasyRemote". If you dont have a "EasyRemote" Account please do this at first.


![image](https://user-images.githubusercontent.com/92332711/186892422-7eef0633-86b5-4d2a-a248-e641d1f16f14.png)

5. Have fun with your heatpump in Home Assistant. 
