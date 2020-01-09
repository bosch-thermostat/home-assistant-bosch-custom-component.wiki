Instructions to setup dev environment

# Windows

## Windows setup using Windows Subsystem Linux 

Follow the insutrctions here: https://docs.microsoft.com/en-us/windows/wsl/install-win10 and setup WSL on your machine. For this documentation, we will use Ubuntu LTS 18.04 as the distribution. 

First, start the Ubuntu termainal by going to Windows key and searching for `Ubuntu 18.04 LTS`.

Then, install `Python 3.8` and `VirtualEnv`.

```
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.8 python3.8-venv

cd ~
git clone https://github.com/pszafer/home-assistant-bosch-custom-component.git
git clone -b dev https://github.com/moustic999/bosch-thermostat-http-client-python.git
mkdir homeassistant .homeassistant .homeassistant/custom_components
cd homeassistant
python3.8 -m venv venv
source venv/bin/activate
pip3.8 install homeassistant bosch-thermostat-http-client
rm -rf venv/lib/python3.8/site-packages/bosch_thermostat_http
ln -s ~/bosch-thermostat-http-client-python/bosch_thermostat_http venv/lib/python3.8/site-packages/bosch_thermostat_http
ln -s ~/root/.homeassistant/custom_components/bosch ~/home-assistant-bosch-custom-component/custom_components/bosch/
hass
```

## Docker on Windows.

