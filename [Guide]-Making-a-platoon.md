This tutorial assumes you have a functioning development environment and understand the basics of YML.

**Step one: Planning your platoon**

Each platoon should have:
<ol>
  <li>A name and description/li>
  <li>A nation, company, paramilitary group or an existing, or lore-friendly entity it represents</li>
  <li>A designated ship (Civilian/Merc, UA, TWE, Corporate)</li>
  <li>A gameplay focus that makes it different from existing platoons</li>
  <li>Some map(s) in mind you think would fare well with your platoon</li>
</ol>



**Step two: Playercount and ranks**
You should have an idea in mind of how many players, and which modes and maps you want your platoon to support.
Certain platoons make more sense in different situations:
Example: Weyland Yutani spec ops do not make sense in insurgency but are a perfect fit for almost any Force on Force configuration.

Gear and the roles supported by your platoon should be representative of what you want it to play in while also being fun.

By default, the platoon system supports as many and as little of the default Opfor/Govfor roles as you want to add (more info on that in setup)




**Step Three: Making your gear vendors**
Gear is distributed primarily via gear vendors, you need a minimum one and a maximum of 14.
Currently, all gear you want the platoon to have should be accessible via vendor although in the future I will be swapping over to a reworked logisitcs system

You should have a vendor for most standard roles you want to support, and additional ones work if you want people to pick as needed at runtime.

Examples of some vendors to create
<ol>
  <li>Rifleman vendor/li>
  <li>Corpsman vendor/li>
  <li>Engineer vendor)</li>
  <li>etc</li>
</ol>


***

    - type: entity
  parent: ColMarTechBase
  id: AU14USCMclothingequipmentvendor
  name: USCM apparel vendor
  description: An automated rack hooked up to a small storage of standard marine apparel.
  components:
  - type: AccessReader
    access:
    - [ "CMAccessMarinePrep" ]
  - type: Sprite
    sprite: _AU14/Structures/Vendors/uscmgearrack.rsi
  - type: CMAutomatedVendor
    sections:
    - name: Fatigues
      entries:
      - id: AU14DesertFatigues
        amount: 30
      - id: AU14JungleFatigues
        amount: 30
      - id: AU14SnowFatigues
        amount: 30
      - id: AU14MixedSnowFatigues
        amount: 30
    - name: Footwear
      entries:
      - id: CMBootsBlack
        amount: 20
      - id: CMBootsBrown
        amount: 20
      - id: AU14BootsJungle
        amount: 20
    - name: Gloves
      entries:
      - id: CMHandsBrown
        amount: 20
      - id: AU14PVEHandsInsulatedBlackMarine
        amount: 20
      - id: AU14PVEHandsFingerlessBlackGloves
        amount: 20
      - id: AU14PVEHandsFingerlessBrownGloves
        amount: 20
    - name: Webbings
      entries:
      - id: AU14WebbingMagazine
        amount: 25
      - id: AU14WebbingUtility
        amount: 25
      - id: AU14WebbingDumpPouch
        amount: 25
      - id: AU14WebbingAdminPouch
        amount: 15
      - id: AU14WebbingDropPouch
        amount: 15
      - id: AU14WebbingKnivesFilled
        amount: 1
    - name: Headgear
      entries:
      - id: AU14DesertM10Helmet
        amount: 25
      - id: AU14JungleM10Helmet
        amount: 25
      - id: AU14DesertBoonieHat
        amount: 25
      - id: AU14JungleBoonieHat
        amount: 25
      - id: AU14JunglePatrolCap
        amount: 25
      - id: AU14DesertPatrolCap
        amount: 25
      - id: AU14JungleFlapCap
        amount: 25
      - id: AU14DesertFlapCap
        amount: 25
      - id: RMCM5CameraGear
        amount: 25
    - name: Headsets
      entries:
      - id: AU14HeadsetSectionMarine
        amount: 20
    - name: Heads Up Display
      entries:
      - id: RMCVisorSquad
        amount: 25
      - id: RMCVisorWelding
        amount: 5
    - name: Armor
      entries:
      - id: AU14ArmorM3JungleOne
        amount: 25
      - id: AU14ArmorM3JungleTwo
        amount: 25
      - id: AU14ArmorM3JungleThree
        amount: 25
      - id: AU14ArmorM3DesertOne
        amount: 25
      - id: AU14ArmorM3DesertTwo
        amount: 25
      - id: AU14ArmorM3DesertThree
        amount: 25
    - name: Armor Components
      entries:
      - id: AU14KitJungleArmor
        amount: 25
      - id: AU14KitDesertArmor
        amount: 25
      - id: AU14ArmorGarbShotgunShellHolder
        amount: 2
      - id: AU14ArmorGarbJunglePoncho
        amount: 25
      - id: AU14ArmorGarbDesertPoncho
        amount: 25
    - name: Backpack
      entries:
      - id: CMBackpackMarine
        amount: 15
      - id: AU14IMPBackpackMarine
        amount: 3
      - id: AU14TechBackpackMarine
        amount: 3
      - id: CMSatchelMarine
        amount: 15
#      - id: Marine Chestrig
#        amount: 15
      - id: RMCSatchelWelderChestrig
        amount: 2
      - id: RMCScabbardShotgun
        amount: 2
      - id: RMCBackpackAmmo
        amount: 1
    - name: Belts
      entries:
      - id: CMBeltMarine
        amount: 25
      - id: RMCBeltGrenade
        amount: 2
      - id: RMCM276ShotgunShellLoadingRig
        amount: 2
      - id: RMCBeltHolsterPistol
        amount: 15
      - id: RMCBeltHolsterRevolver
        amount: 15
#      - id: M276 Pattern M82F Holster Rig
#        amount: 5
      - id: CMBeltKnifeFilled
        name: M276 Knife Rig (Full)
        amount: 1
      - id: RMCBeltUtilityGeneral
        amount: 15
    - name: Pouches
      entries:
      - id: RMCPouchBayonet
        name: Bayonet Sheath
        amount: 15
      - id: RMCPouchFlareFilled
        name: Flare Pouch (Full)
        amount: 15
      - id: RMCPouchDocumentSmall
        amount: 1
      - id: RMCPouchMagazine
        amount: 15
      - id: RMCPouchMagazineLarge
        amount: 2
      - id: RMCPouchShotgunLarge
        amount: 4
      - id: RMCPouchGeneralMedium
        amount: 15
      - id: RMCPouchGeneralLarge
        amount: 2
      - id: RMCPouchMagazinePistol
        amount: 15
      - id: RMCPouchMagazinePistolLarge
        amount: 2
      - id: RMCPouchPistol
        amount: 15
      - id: RMCPouchConstruction
        amount: 1
      - id: RMCPouchExplosive
        amount: 1
      - id: RMCPouchTools
        amount: 15
#      - id: Sling Pouch
#        amount: 1
    - name: Mask
      entries:
      - id: CMMaskGas
        amount: 20
      - id: CMMaskCoif
        amount: 10
      - id: RMCMaskScarfBlack
        amount: 10
      - id: RMCMaskScarfGray
        amount: 10
      - id: RMCMaskScarfTan
        amount: 10
      - id: RMCMaskTornScarfGreen
        amount: 10
      - id: RMCMaskTornScarfDesert
        amount: 10
      - id: RMCMaskTornScarfSnow
        amount: 10
      - id: RMCMaskTornScarfBlack
        amount: 10
      - id: RMCMaskSmockBlack
        amount: 10
      - id: RMCMaskNeckerchiefGray
        amount: 10
    - name: Glasses & Goggles
      entries:
      - id: AU14GogglesM1A1ClearBallistic
        amount: 20
      - id: AU14GogglesM1A1Ballistic
        amount: 20
      - id: AU14GogglesM1A1DarkBallistic
        amount: 20
      - id: AU14GogglesM1A1LaserBallistic
        amount: 20
      - id: AU14GogglesM1A1OrangeBallistic
        amount: 20
      - id: AU14GogglesM1A1PolarizedBallistic
        amount: 20
      - id: AU14GogglesM60
        amount: 20
      - id: RMCGlassesMarineRpg
        amount: 20
      - id: AU14GlassesBiMex
        amount: 20
      - id: AU14GlassesBiMexOrange
        amount: 20
      - id: RMCGlassesTriMaxBronze
        amount: 20
    - name: Helmet Garb
      entries:
      - id: AU14HelmetGarbM10SkrimJungle
        amount: 20
      - id: AU14HelmetGarbM10SkrimDesert
        amount: 20
      - id: AU14HelmetGarbM10SkrimSnow
        amount: 20
      - id: AU14HelmetGarbM10RainCover
        amount: 20
      - id: AU14HelmetGarbM10Netting
        amount: 20
      - id: RMCHelmetGarbGasmaskJungle
        amount: 20
      - id: RMCHelmetGarbGasmaskDesert
        amount: 20
             
          </head>


