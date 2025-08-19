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
    mode: ForceonForce```