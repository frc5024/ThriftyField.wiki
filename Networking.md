Every field device connects through either the Network Switch, or the [Field Wifi Network](https://github.com/frc5024/ThriftyField/wiki/Field-Wifi-Network). This page outlines the way they all connect, and a reference list of mdns addresses.

## Connecting the hardware
The current hardware setup looks like this:
```
Open-Mesh AP         FMB
    |                 |
    +-Network Switch--+
      |||   |||
Blue 1+||   |||
Blue 2-+|   |||
Blue 3--+   |||
            |||
Red 1-------+||
Red 2--------+|
Red 3---------+
```

Plug port 1 of the Open-Mesh AP into port 1 of the network switch. Plug the FMB into port 2 of the switch. Plug the FCI into port 2 of the Open-Mesh AP. All alliance stations plug in to the remaining ports on the network switch.

## Setting up the Open-Mesh AP
The Open-Mesh AP that we use is the same one used on the robots. To set it up, use the **FRC Radio Configuration Utility** with the following settings:
 - Team: `100`
 - Robot Name: `FieldNet`
 - Password: `ThriftyField` (This can be changed)
 - BW Limit: (unchecked)

## Static IP Addresses
The static addresses should be set as follows:
 - Router: `10.0.100.1`
 - FCI: `10.0.100.4`
 - FMB: `10.0.100.5`
 - Driverstations: Dynamic



## Mdns reference
| Address | Device |
| ------- | ------ |
| http://displaymngr.local | Display Manager |
| http://fmb.local | Field Magement Board |
| http://fms.local | Optional replacement for fmb.local |