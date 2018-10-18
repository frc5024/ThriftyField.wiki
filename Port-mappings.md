Unlike FMS or cheesy-arena, ThriftyField allows communication on all ports between teams' driverstations and robots. Although, some of the standard port mappings still apply.

They are:

| Protocol | Port | Type |
| -------- | ---- | ---- |
| UDP/TCP  | 1180 - 1190 | Camera Data |
| TCP      | 1735 | SmartDashboard |
| UDP      | 1130 | DS-to-Robot control data |
| UDP      | 1140 | Robot-to-DS status data |
| HTTP     | 80 | Camera/web interface |
| HTTP     | 443 | Camera/web interface (secure) |
| UDP/TCP  | 554 | Real-Time Streaming Protocol for h.264 camera streaming |

Another thing that sets ThriftyField apart is, it does not collect telemetry data from robots for statistical purposes. 

## ThriftyField FMS Ports

| Protocol | Port | Type |
| -------- | ---- | ---- |
| UDP | 1121 | For sending json data to the driverstations about states |
| TCP | 1750 | Driverstations attempt to open tcp connections to FMS on this port to notify FMS that they are ready to connect | 