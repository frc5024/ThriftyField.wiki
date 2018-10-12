The main goal of ThriftyField is to have the lowest possible hardware cost while maintaining good reliability. Some of the hardware used may not b the best, but it gets the job done.

| Name | Nickname | Cost (CAD) | Use |
| ---- | -------- | ---------- | --- |
| Arduino Uno R3 | Field Control Interface (FCI) | $30 | Gets data from field sensors and relays information to the FMB|
| Raspberry pi 3 b+ | Field Management Board (FMB) | $52 | The "centre" of the field. calculates scores, manages teams / alliances, outputs data to the apiserver. Also broadcasts a wifi network for other devices and displays |
| Raspberry pi 3 b+ (or chromebook in dev mode) | Display Manager | $52 (up to $500 for chromebook) | Takes data from the FMB and produces the audience display and the pit display |
| A phone or tablet | Referee Display | (Free for us) | Connects to the FMB and uses the Display Manager to control things like colored flags, match setup (selecting teams), score modification, and e-stopping robots |
| A chromebook + projector / tv | Audience Display | (Free for us) | Connects to the Display Manager and projects the audience display for people to see |
| TP-Link 8 Port Ethernet Switch | Network Switch | $30 | Each device connects through this switch. Details are outlined on the [Networking](https://github.com/frc5024/ThriftyField/wiki/Networking) page. (buy: https://www.amazon.ca/dp/B00A121WN6/) |