Instructions to setup dev environment

## Windows setup using Windows Subsystem Linux 

Follow the insutrctions here: https://docs.microsoft.com/en-us/windows/wsl/install-win10 and setup WSL on your machine. For this documentation, we will use Ubuntu LTS 20.04 as the distribution. 

First, start the Ubuntu termainal by going to Windows key and searching for `Ubuntu 20.04 LTS`.

## Ubuntu

Then, install `Python 3.8/3.9` and `virtualenv`.
Commands below are for python 3.8. If you have python 3.9 replace python3.8 with python3.9.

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
mkdir bosch
cd bosch
python3.8 -m venv venv
source venv/bin/activate
pip3.8 install bosch-thermostat-client
```

Run
```bash
bosch_cli scan --host=SERIAL --token=XXXX --password=YYYY --protocol=XMPP --device=IVT
```

For more info about command creation run:
```
bosch_cli scan --help
```