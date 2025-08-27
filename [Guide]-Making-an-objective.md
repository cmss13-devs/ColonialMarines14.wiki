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


**Step Two: Making your Objective Component (generic)**

Every objective marker has at a minimum:
A generic objective component and then one specific to the objective type (fetch, capture, kill etc)

Make a marker entity like before  add an AuObjectiveComponent, there are lots of different fields, I will explain them all below:
```
Maxplayers: If the server playercount is above this value, the objective can not be rolled
ApplicableModes: Which modes the objective can be rolled in
disallowedThreats: if a threat from this list is selected, the objective will not be rolld
possiblefactions: Which faction this objective can roll for (Govfor, opfor, clf, scientist)
repeating: If true, this objective will spawn again after completion.
objectivelevel: 1 minor objective, 2 major objective, 3 win objective
timer: if the objective is not completed by the end of this timer (from roundstart) it is marked as failed
custompoints: if you want the completion of your objective to provide more or less the standard amount of winpoints for its level. 
ObjectiveDescription: What your objective is shown as in the objective console
factioneutral: if true, then if this objective is rolled all factions will receive it.
maxrepeating: the max amount of times this a repeating objective can be completed
roundEndMessage: the win message to be displayed if this is a win objective
blacklistedplatoons: Platoons in this list can not receive this objective
alwaysroll: this objective will always be selected if the platoon is not blacklisted and the mode is correct
objectiveweight: increase/decrease the chance this obj will be selected
whiteistedplatoons: if set, only whitelisted platoons can be selected
```


**Step Two: Making your Objective Component (Specific)**
Each objective also has a component specific to its type, follow the guide for your specific objective and then come back to this one.


Hack:

Capture Point/Capture and hold: https://github.com/AU-14/AU-14/wiki/%5BGuide%5D-Making-a-capture-objective

Fetch: https://github.com/AU-14/AU-14/wiki/%5BGuide%5D-Fetch-objective-creation

Arrest:

Kill: https://github.com/AU-14/AU-14/wiki/%5BGuide%5D-Making-a-kill-Objective

Evacuate: 

Destroy: