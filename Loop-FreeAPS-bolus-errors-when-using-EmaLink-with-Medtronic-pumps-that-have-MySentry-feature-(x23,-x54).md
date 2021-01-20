Medtronic pumps series x23 and x54 (523, 554, 723, 754) have a feature called MySentry. The pumps
having this feature are sending every ~5minutes a status update packet. If you manage to correctly receive
this packet, you avoid waking up the pump on a regular basis and asking for the same information.

Loop / FreeAPS have implemented a mechanism to use this feature, by sending a received command with a very long timeout to RileyLink / EmaLink. When a new command needs to be sent, this receive command will be interrupted and the new command will be sent.
EmaLinks with firmware subg_rfspy 2.2.16 may not react quick enough to the sequence of active->idle->active and you may get a bolus error. When Autobolus branch is used, this will result in yellow/red loops. Firmware versions 2.2.19 and above removed this issue.

Still, disabling the MySentry feature in Loop/FreeAPS ([as described in this document](https://github.com/sks01/EmaLink/blob/master/Disable%20MySentry%20feature%20in%20Loop%20or%20FreeAps.pdf)) is recommended to significantly increase the battery life of your EmaLink. There is no other known negative impact of disabling this feature.