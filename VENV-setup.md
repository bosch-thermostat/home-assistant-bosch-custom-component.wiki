Instructions to setup dev environment

## Windows setup using Windows Subsystem Linux 

Follow the insutrctions here: https://docs.microsoft.com/en-us/windows/wsl/install-win10 and setup WSL on your machine. For this documentation, we will use Ubuntu LTS 18.04 as the distribution. 

First, start the Ubuntu termainal by going to Windows key and searching for `Ubuntu 18.04 LTS`.

## Ubuntu

Then, install `Python 3.8` and `virtualenv`.

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.8 python3.8-venv
```

## Arch

```bash
pacman -S python
```

## Configure VENV

Clone and install the different components

```bash
cd ~
git clone https://github.com/bosch-thermostat/home-assistant-bosch-custom-component.git
git clone -b dev https://github.com/bosch-thermostat/bosch-thermostat-client-python.git
mkdir homeassistant .homeassistant .homeassistant/custom_components
cd homeassistant
python3.8 -m venv venv
source venv/bin/activate
pip3.8 install homeassistant bosch-thermostat-client
```