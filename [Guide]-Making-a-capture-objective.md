A capture objective differs from most objectives in that is a structure you must map, where you want it to be.

For capture objectives the following fields will be ignored:

```
factionneutral
repeating
```
any faction the objective is configured for can participate in a capture objective


**Options**
```
Flaghealth: how much melee the damage the flag can take before being lowered
hoisttime: How much time it takes to raise the flag
airfield: set this to an LZ name to set the faction controller to whoever controls this point
comms: (not yet implemented)
onceonly: if true, this objective will complete immediately upon capture
maxholdtimes: How many times this objective can give points before 3
pointincrementtime: time between points given (ie if maxholdtimes is 2 and pointincrementtime is 180 you would receive x points, every 3 minutes a maximum of 2 times
```