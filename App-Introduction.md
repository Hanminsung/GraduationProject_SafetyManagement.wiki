# Safety management application for construction site workers
## Instruction

There are many risk factors in the construction site. Safety equipment protects workers from these many risk factors.
However, as workers are being driven by construction costs and construction time, they sometimes work without proper safety equipment.
So, at a construction site of a certain size or more, you have a safety manager who monitors the work environment of workers.
The safety manager must ensure the safety of all workers. So we started the project for two purposes. <br> <br> **1. Reduce workload of safety managers <br> 2. Protect workers from hazards** <br> <br>To do this, we want to automatically check whether workers are wearing safety equipment.


Whether equipment is worn can be found in the beacon. (A beacon is a device that periodically transmits a signal to transmit location information, such as a beacon or a lighthouse using low-power Bluetooth or BLE technology.) Enter the ID of each device that the individual has received at the time of membership. (ID = beacon identification ID)
<br> <br> When an event occurs in which the equipment is turned off and the beacon is powered off, the beacon no longer sends a signal. This will cause the database on the server to fluctuate, and operators and administrators will be alerted by alarms. Likewise, if the operator is wearing the equipment again and the beacon is signaled, the change will be visible. <br> <br> When the equipment is released for 10 ~ 15 seconds considering the trade off between the beacon and the battery usage of the worker's smartphone and the need to know whether the worker wears it, It is set to happen. (Depending on network conditions)
<br> <br> Here is the main view of the manager account and the worker account. Employees can only see whether personal equipment is worn, and managers can check for equipment wear for the entire group.
<br><br>![keyfeature](https://user-images.githubusercontent.com/23092226/41218201-3a497f74-6d95-11e8-8c00-505f4229bc40.png)