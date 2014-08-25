
### LAN Configuration Adapter
```
define hmusb HMLAN 127.0.0.1:1234
attr hmusb hmId FAC111
```

***

### Thermostatic Valve
Activate burst mode
```
set <name> regSet burstRx on
```
Deactivate window open mode
```
set <name> regSet winOpnMode off
```
Deactivate mode switching
```
set <name> modusBtnLock off
```

***

### Wall Thermostat
Use measured temperature for TRV
```
set wallThermostat_Weather peerChan 0 TRV_Weather single set
```
Control TRV from wall thermostat
```
set wallThermostat_Climate peerChan 0 TRV_Climate single set
```