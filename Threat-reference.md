ID (string, required)
Unique prototype identifier for this threat. Set via IdDataField.

blacklistedPlatoons (List<string>, optional)
List of platoon identifiers that are excluded from encountering this threat. Defaults to empty list.

WhitelistedPlatoons (List<string>, optional)
List of platoon identifiers that are exclusively allowed to encounter this threat. Defaults to empty list.

threatweight (int, optional)
Relative weight used when randomly selecting threats. Higher values increase selection chance. Defaults to 1.

winconditions (List<string>, optional)
List of game rule prototype IDs to add as win conditions for this threat (e.g. "KillAllGovforRule", "ThreatSurviveRule"). Defaults to empty list. Also useful for adding misc gamerules.

roundstartspawns (ProtoId<PartySpawnPrototype>, optional)
Prototype ID of the PartySpawnPrototype used to spawn the threat's entities at round start.

threatratio (float, optional)
Fraction of the player population allocated to the threat faction at round start. Defaults to 0.25.  (deprecated)

thirdpartyratio (float, optional)
Fraction of the player population allocated to a third-party faction at round start. Defaults to 0.15. (deprecated)

blacklistedgamemodes (List<string>, optional)
List of game mode IDs that this threat cannot appear in. Defaults to empty list.

whitelistedgamemodes (List<string>, optional)
List of game mode IDs that this threat is exclusively allowed to appear in. If empty, no whitelist restriction is applied. Defaults to empty list.

maxplayers (int, optional)
Maximum player count for this threat to be eligible for selection. Defaults to 100.

minplayers (int, optional)
Minimum player count required for this threat to be eligible for selection. Defaults to 0.
objectivewhitelist (List<string>, optional)
List of objective IDs that are exclusively allowed to roll alongside this threat. If empty, no restriction is applied. Defaults to empty list.

winmessage (string?, optional)
Custom message displayed at round end if this threat's faction wins. Defaults to null.

maxthirdParties (int, optional)
Maximum number of third-party faction members allowed during this threat. Defaults to 7.

thirdpartyinterval (int, optional)
Time interval in seconds between third-party reinforcement spawns. Defaults to 2900.

hiveevolution (bool, optional)
If true, enables hive evolution messaging for xeno-type threats. Defaults to false.

loreprimer
loreprimer put on the planet