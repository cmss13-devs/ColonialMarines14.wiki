A fetch objective works by checking if an entity(s) is returned to a specific tile on the map. You have great control over how many you want to spawn, where they should be returned to, etc;


**Step one: Add the fetchobjectivecomponent**
Add a FetchObjectiveComponent to the same  marker as your objectivecomponent, it can be configured as follows:

```
entitytospawn: This is the item that needs to be fetched

markerentity: Use this if you want to use a custom marker for spawning your objective entities. If none is set, it will use a generic one.a

amounttofetch: The amount of items that need to be fetched to complete the objective.

amountospawn: the amount of fetch entities that will be spawned (iterating over each marker entity and/or generic.

customereturnpointid: Set this if you want your marker to be returned to a specific place.

UseAnyEntity: If true, any entity matching the entitytospawnid can be submitted

Spawnother: Will spawn the entitytospawn, but not let it be fetchable, a good use case is if you want to say harvest patches from spawned corpses.
```

**Step two: Making your spawn markers**

Fetch objectives are spawned at markers with the FetchObjectiveMarkerComponent
You can make one as follows:

```
- type: entity
  name: Fetch Example Marker
  parent: MarkerBase
  id: FetchExampleMarker
  components:
  - type: Sprite
    state: red
  - type: FetchObjectiveMarker
    fetchid: myfetchmarker
    generic: false

```

fetchid must be the same markerentity if you intend to use a custom spawn marker. Generic should only be set if you want your marker to be generic (why would you do this?)


**Step three: Making your return point**

As stated earlier, return points can be either be generic or specific to your objective.

Remember, each ship plus CLF baseshould be mapped with a return point so you may not always want to use this.

```
- type: entity
  name: Fetch Example Return Point Marker
  parent: MarkerBase
  id: FetchExampleMarkerReturnPoint
  components:
  - type: Sprite
    state: red
  - type: FetchObjectiveMarker
    returnid: myfetchmarker
    generic: false

```

if you want to use a custom return point make sure its returnid matches the one set in customereturnpointid

**Step Four: mapping**


To finish your fetch objective make sure:

You have at least one generic fetch return marker 

You have at least one generic fetch spawn marker 

An objective entity with your generic objective component AND your fetchobjective component. |

Place it all down, and if setup correctly your objective will be configured for your mode(s)

**Notes**

If your fetch objective is faction neutral then it will be a race for whoever can collect the item(s) first

