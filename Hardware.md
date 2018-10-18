The main goal of ThriftyField is to have the lowest possible hardware cost while maintaining good reliability. Some of the hardware used may not b the best, but it gets the job done.

| Name | Nickname | Cost (CAD) | Use |
| ---- | -------- | ---------- | --- |
| Raspberry pi 3 b+ | Field Control Interface (FCI) | $52 | Gets data from field sensors and relays information to the FMB|
| Raspberry pi 3 b+ | Field Management Board (FMB) | $52 | The "centre" of the field. calculates scores, manages teams / alliances, outputs data to the apiserver. Also hosts an http server for displays to connect to |
| A phone or tablet | Referee Display | (Free for us) | Connects to the FMB and uses its web-based interface to control things like colored flags, match setup (selecting teams), score modification, and e-stopping robots |
| A chromebook + projector / tv | Audience Display | (Free for us) | Connects to the Display Manager and projects the audience display for people to see |
| Linksys SRW208 | Network Switch | $189 | Each device connects through this switch. Details are outlined on the [Networking](https://github.com/frc5024/ThriftyField/wiki/Networking) page. |
| Open-Mesg OM5P-AN | Wifi AP | $135 | Every display and ref panel connects to the fmb's server via the wifi network produced by this router |
|  | Total Cost: | $428 |  |