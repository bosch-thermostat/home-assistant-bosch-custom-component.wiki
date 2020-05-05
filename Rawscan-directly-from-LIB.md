If you don't have lib and venv installed follow page: [VENV setup](https://github.com/bosch-thermostat/home-assistant-bosch-custom-component/wiki/VENV-setup)

# in VENV
```
bosch_scan --help
```

example usage for NEFIT:
```
bosch_scan --host serialnumber --token token --password password --protocol XMPP --device NEFIT
```

It will generate json file which you need to provide in your issue.