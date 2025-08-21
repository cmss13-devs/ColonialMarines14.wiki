This tutorial assumes you have a functioning development environment and understand the basics of YML.

**Step one: Planning your platoons lore**

Each platoon should have:
<ol>
  <li>A name and description </li>
  <li>A nation, company, paramilitary group or an existing, or lore-friendly entity it represents</li>
  <li>A designated ship (Civilian/Merc, UA, TWE, Corporate)</li>
  <li>A gameplay focus that makes it different from existing platoons</li>
  <li>Some modes(s) in mind you think would fare well with your platoon</li>
  <li>Some map(s) in mind you think would fare well with your platoon</li>
</ol>



**Step two: Planning WHERE to put your platoon**
You should have an idea in mind of how many players, and which modes and maps you want your platoon to support.
Certain platoons make more sense in different situations:
Example: Weyland Yutani spec ops do not make sense in insurgency but are a perfect fit for almost any Force on Force configuration.

Gear and the roles supported by your platoon should be representative of what you want it to play in while also being fun.

By default, the platoon system supports as many and as little of the default Opfor/Govfor roles as you want to add (more info on that in setup)

**Step Three: Job and Class Overrides**

The jobClassOverride field allows you to let a player spawn as a role not available in the latejoin/character menu when spawning.

For example:
 jobClassOverride:
    SquadRifleman: UPRifleman
Would spawn any rifleman on that platoon as a UPP Rifleman.

If your ranks and skills are already similar to the basic platoon ones (LACN,USCM) or you don't care you don't need to worry about this

jobSlotOverride just lets you set the proportion of jobs (more squad rifleman, corpsmen, etc) this WILL be affected by job slot scaling.

If you only want your platoon to be accessible at certain player populations set the MaxTeamSize datafield to any integer




**Step Four: Making your gear vendors**

Clothing and basic gear is distributed primarily via gear vendors, you need a minimum one and a maximum of 14.

You should have a vendor for most standard roles you want to support, and additional ones work if you want people to pick as needed at runtime.

Examples of some vendors to create
<ol>
  <li>Rifleman vendor/li>
  <li>Corpsman vendor/li>
  <li>Engineer vendor)</li>
  <li>etc</li>
</ol>




[Vendor Example](Resources/Prototypes/_AU14/marinevendors.yml)

**Step Four: Making your Req List**



If you want your platoon to work on high population gamemodes and maps you need to make an ASRS list that works with the existing budget balance.

[Req Example](https://github.com/AU-14/AU-14/tree/master/Resources/Prototypes/_RMC14/Catalog/Cargo/requisitions_catalog.yml)

You can determine how reliant you want your platoon on vendors/budget based on your plans for how you want the platoon used and what modes you want it in.

The more ubiquitous you want it to be, the more you have to think about balancing that dichotomy.

**Step Five: Typing it out**
Platoons are by default designated in Resources\Prototypes\_AU14\gamemode\platoons.yml but any YML file will work.

Platoon example:
```
- type: platoon
  id: USCM
  name: USCM Platoon
  VendorToMarker:
    Rifleman: AU14USCMequipmentvendor
    Clothing: AU14USCMclothingequipmentvendor
    Weapons: AU14USCMWeaponsVendor
    SWeapons: AU14USCMSpecialWeaponsVendor
    Corpsman: AU14USCMcorpsmanvendor
    Arifleman: AU14USCMSGequipmentvendor
    Dcc: AU14USCMaircrewvendor
    OperationsOfficer: AU14USCMcommandequipmentvendor
    Rto: AU14RTOVendor
    SectionSergeant: AU14USCMsectionleaderequipmentvendor
    Pilot: AU14AircrewWeaponsVendor
    ExtraVendor1: VMarkerOpforDeco5
    Deco1: VMarkerOpforDeco5
  possibleships:
      - Riptide
  jobClassOverride:
    SquadRifleman: RMCSPPRifleman
    SquadAutomaticRifleman: RMCSPPRifleman
```
A job class override will combine the gear, IDs and factions into  a new job.

Class overrides can contain essentially everything but a headset.

**Step 6: Adding to planets**

To add your platoon to a planet simply add the YML ID to any planet at Resources\Prototypes\_AU14\Maps\planets.yml
PlatoonGovfor, Or PlatoonOpfor field.

Example: 

    platoonsOpfor:
    - UPP
    - WEYU
    - LACN
    platoonsGovfor:
    - LACN
    - USCM

Currently, the only mode supporting Opfor is Force on Force.


**Other platoon fields**

```
Language (currently unused)

PlatoonFlag (a flag sprite state for capture objectives (not yet implemented)

PossibleFighters (unused, don't add will update guide)

PossibleDropships (same as above)

```
