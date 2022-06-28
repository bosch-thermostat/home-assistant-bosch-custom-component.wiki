In the newest version of component 0.18 (which is compatible only with HA 2022.6 and newer) there is new api introduced which is used only for gather statistics.
Home Assistant in normal usage wants to get "current" entity state and it's HA job to calculate past stats.
Unfortunately Bosch API gives only past data (for most devices hourly past data, for some only day past data).

In standard "version" I used to put last hour as current state of sensor, so in reality it was one hour shifted or full day shifted in some cases.
In "new api version" component fetches data from Bosch API and put it directly into statistics table into database.

It has some disadvantages as those data could be used only by Energy dashboard panel (or energy graphs).

To enable new API go to Settings -> Devices & Services -> find Bosch and click Configure.
![image](https://user-images.githubusercontent.com/690510/176170990-4d71d273-9097-4ec5-beda-8cc0c9a9b5fd.png)

