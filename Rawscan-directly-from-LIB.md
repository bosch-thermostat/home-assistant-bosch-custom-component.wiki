If you don't have lib and venv installed follow page: [VENV setup](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/VENV-setup)

# in VENV
```
bosch_cli scan --help
```

example usage for NEFIT:
```
bosch_cli scan --host serialnumber --token token --password password --protocol XMPP --device NEFIT
```

example usage for IVT:
```
bosch_cli scan --host <serialnumber or IP> --token token --password password --protocol HTTP|XMPP --device IVT
```

It will generate json file which you need to provide in your issue.