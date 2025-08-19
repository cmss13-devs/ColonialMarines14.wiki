Objectives in aliens universe are used in: Prometheus, Insurgency, Distress Signal, and force on force mode.
it a universal system of making a wide variety of gameplay goals  using only YML.

**Step one: Making your objective master**

Objective masters are used for controlling how many objectives are spawned, what factions they are applicable for, how many are needed to complete etc.

To begin, just make a blank marker entity and ObjectiveMaster component.

```- type: entity
  name: Objective Master
  parent: MarkerBase
  id: ObjectiveMasterExample
  components:
  - type: Sprite
    state: red
  - type: ObjectiveMaster
    mode: ForceonForce
```

First up, designate your mode variable, this determines which MODE your objective master will be used in. If a map has more than one objective master with different modes it will choose the applicable ones. if it has none, it will default to normal values.

Each team has their own fields:

```
MinorObjectives
MajorObjectives
Winpoints
```
Minor objectives, are less important supplemental ones, major objectives are well, more important and winobjectives grant the completing team a victory after completed. (don't worry about those for now)

So, if I wanted to configure an objective master for my map, for force on force I could set it to:

```
- type: entity
  name: Objective Master
  parent: MarkerBase
  id: ObjectiveMasterBaseFOF
  components:
  - type: Sprite
    state: red
  - type: ObjectiveMaster
    mode: ForceonForce
    govforMinorObjectives: 10
    govforMajorObjectives: 5
    opforforMinorObjectives: 10
    opforforMajorObjectives: 5
    winpointsgovfor: 100
    winpointsopfor: 100
```

After that, all I would need to do is place it somewhere on map. (Top left is standard, best to put it there) ship maps/shuttles should NEVER have any objectives placed on them.