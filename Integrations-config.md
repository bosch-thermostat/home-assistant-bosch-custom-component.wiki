To setup component go to Integration page in Home Assistant, click + to add integration and choose
Bosch thermostat.

# First step. Login information
Then screen will appear:

[[https://user-images.githubusercontent.com/690510/63684315-e76ee000-c7fc-11e9-8562-df24e1dd6fb0.png|width=300px]]

Now you have to find sticker on your KM device (sample sticker below) and put info as follows:
* IP Address -> ip address of your device
* Access token -> password from sticker without dashes (-)

[[https://user-images.githubusercontent.com/690510/63684441-33ba2000-c7fd-11e9-848c-b32c7b505417.png|width=300px]]

* Password -> password you set in application

# Second step. Sensor choose.

Now you can choose sensors you want for component to fetch. Choose at least one.

It's up to you how many sensors you include in list, but too many might break connection between HA and your gateway after sometime (especially if you are using Android app as well). It's hard to say specific amount of sensor is safe to include.

I'm always testing on 10 sensors.

[[https://user-images.githubusercontent.com/690510/68457086-b731bd80-01ff-11ea-9b0f-239f0f681b03.png|width=300px]]

*This list is not editable for now!*
If you want add new sensor you gonna need to hack config entries file or delete integration and re-add it again.

# Third steps. Areas.

If you want put devices in areas. Wait for about 5 seconds and choose area for gateway. More devices should come up on the screen. Choose areas you want. Click submit.

# Configuration done!