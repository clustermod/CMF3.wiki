# Functions Documentation
This page details the usage of functions and how to call them.

## Contents
* [**Event Scripts**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#event-scripts)
  * [init.sqf](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#initsqf)
  * [initPlayerLocal.sqf](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#initplayerlocalsqf)
  * [onPlayerKilled.sqf](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#onplayerkilledsqf)
  * [onPlayerRespawn.sqf](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#onplayerrespawnsqf)
  * [init3DEN.sqf](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#init3densqf)
* [**Required Utility Functions**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#required-utility-functions)
  * [EMFRoleSet](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#emfroleset)
* [**kosherArsenal**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenal)
  * [kosherArsenalLoad](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenalload)
  * [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenal-1)
  * [kosherAmmoBox](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherammobox)
  * [kosherArsenalForce](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenalforce)
* [**Limited Respawns**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawns)
  * [limitedRespawns](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawns-1)
  * [limitedRespawnsSet](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawnsset)
* [**Eric's Damage Handling Modification (EDHM)**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#erics-damage-handling-modification)
  * [edhm_vehicleinit](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#edhm_vehicleinit)
  * [armorFire](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#armorfire)
  * [handleCameraEffects](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#handlecameraeffects)
  * [handleEffects](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#handleeffects)
  * [handleMedical](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#handlemedical)
  * [handleUnitOnFire](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#handleunitonfire)
  * [largeExplosion](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#largeexplosiont)
  * [mediumExplosion](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#mediumexplosion)
  * [smallExplosion](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#smallexplosion)
  * [postProcess](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#postprocess)
* [**Miscellaneous gameplay utilities**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#miscellaneous-gameplay-utilities)
  * [restrictedVehicle](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#restrictedvehicle)
  * [repairRearmTrigger](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#repairrearmtrigger)
  * [rallyPoint](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#rallypoint)
  * [safeStart](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#safestart)
  * [slingPrimary](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#slingprimary)
  * [tracers](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#tracers)
  * [unitInvestigate](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#unitInvestigate)
* [**Miscellaneous utilities**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#miscellaneous-utilities)
  * [enhancedAttachTo](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#enhancedattachto)
  * [setDate](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#setdate)
  * [zeusFPS](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#zeusfps)
  * [preventProne](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#preventprone)
  * [countDown](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#countdown)
  * [slotLimit](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#slotlimit)
  * [notZeus](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#notzeus)
  * [resizeMapMarkers](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#resizemapmarkers)
  * [getParamValue](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#getparamvalue)
  * [nearestPlayer](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#nearestplayer)
* [**Init functions**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#init-functions)
  * [setSkill](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#setskill)
  * [blockTextChat](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#blocktextchat)
*** 
## Event Scripts
Arma default event scripts, to see the initialzation order go to: [Initialization Order](https://community.bistudio.com/wiki/Initialization_Order)
### init.sqf
mission initialization, executed on server side when mission is started (before briefing screen).
### initPlayerLocal.sqf
JIP initialization, executed locally when player joins mission.
### onPlayerKilled.sqf
Executed locally when player is killed in a singleplayer or in a multiplayer mission.
### onPlayerRespawn.sqf
Executed locally when player respawns in a singleplayer or in a multiplayer mission with "BASE" respawn type.
### init3DEN.sqf
Executed when loading a scenario in Eden Editor if the file is present. Useful for executing scenario-specific editor functionality. Not included in EMF but is mentioned here since it really helps when using color corrections.
## Required utility functions
### EMFRoleSet
This function sets the team and squad role of a playerunit, due to how i use EMF in missions it is required for a lot of functions in EMF. it is recommended you run this function for each playable unit in your mission.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<Role\>, \<Team\>] call EMF_fnc_EMFRoleSet;  |
| **Parameters:** | Unit: Object - Unit to affect. |
|  | Role: String - Unit's Squad Role as defined in the loadout whitelist. |
|  | Team: Number - (Optional) Sets team. [Default: 0] |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this, "SL"] call EMF_fnc_EMFRoleSet;
```
```sqf
[this, "MED", 1] call EMF_fnc_EMFRoleSet;
```
*** 
## KosherArsenal
This collection of functions are for kosher arsenal. A arsenal system which allows you to select loadout only upon initial respawn with whitelisted items based on squad role.
### kosherArsenalLoad
This function initializes kosherArsenal itself, it must be run locally (eg. from initPlayerLocal.sqf), it is blocking meaning it won't execute any code placed after the function call until the initial spawn arsenal has been exited.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<loadoutArray\>] call EMF_fnc_kosherArsenalLoad;  |
| **Parameters:** | loadoutArray: Array - Array containing the names of the whitelist files to use(files must be in /rsc/loadouts) team number is decided by the element sequence where the first element is team 0. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[["RUSSIA_LATE90_VDV_WDL", "RUSSIA_LATE90_PILOT_MIXED"]] call EMF_fnc_kosherArsenalLoad;
```
```sqf
[["RUSSIA_LATE90_VDV_WDL"]] call EMF_fnc_kosherArsenalLoad;
[false] call EMF_fnc_kosherArsenal;
```
*** 
### kosherArsenal
This function initializes kosherArsenal itself, it must be run locally (eg. from initPlayerLocal.sqf), it is blocking meaning it won't execute any code placed after the function call until the initial spawn arsenal has been exited.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Light\>, \<ForcePrimary\>] call EMF_fnc_kosherArsenal;  |
| **Parameters:** | Light: Boolean - (Optional) When true creates a light source at the arsenal to help with visibility. [Default: false] |
|  | ForcePrimary: Boolean - (Optional) When true will not allow player to exit arsenal unless a primary firearm has been equiped. [Default: true] |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[false, true] call EMF_fnc_kosherArsenal;
```
```sqf
[true] call EMF_fnc_kosherArsenal;
```
```sqf
[["GERMANY_MID90_ARMY_WDL"]] call EMF_fnc_kosherArsenalLoad;
[false] call EMF_fnc_kosherArsenal;
```
*** 
### kosherAmmoBox
This function creates a "Rearm Arsenal" at which players can restock on ammunition, grenades, and misc items. It will allow players to save loadouts as well but won't allow loading or creating new ones. 

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<obj\>] call EMF_fnc_kosherAmmoBox;  |
| **Parameters:** | obj: Object - Object to apply the arsenal to. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this] call EMF_fnc_kosherAmmoBox;
```
*** 
### kosherArsenalForce
This function forces the player into a arsenal similar to the initial spawn arsenal created with [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenal-1)

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>] call EMF_fnc_kosherArsenalForce;  |
| **Parameters:** | obj: Object - Unit to apply the arsenal to. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this] call EMF_fnc_kosherArsenalForce;
```
*** 
## LimitedRespawns
This function library will give affected units a limited amount of respawns. If all provided respawns are spent player will become a spectator upon next respawn.

### limitedRespawns
This function initializes the the limited respawns library and sets the amount of respawns on a unit. it must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<amount\>, \<teamLimit\>] call EMF_fnc_limitedRespawns;  |
| **Parameters:** | amount: Number - Amount of respawns available for unit. |
|  | teamLimit: Number - (Optional) Only apply to supplied team [Default: nil]. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[5] call EMF_fnc_limitedRespawns;
```
```sqf
// 2 respawns for team 0
[2, 0] call EMF_fnc_limitedRespawns;
// 5 respawns for team 1
[5, 1] call EMF_fnc_limitedRespawns;
```
*** 
### limitedRespawnsSet
This function sets the amount of respawns, it's a utility incase the zeus sees a need to add more respawns for a player. It also functions as a revive to bring spectators back to life.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<obj\>, \<amount\>] call EMF_fnc_limitedRespawnsSet;  |
| **Parameters:** | amount: Number - Amount of respawns available for unit. |
|  | obj: Object - Unit to apply it to. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this, 5] call EMF_fnc_limitedRespawnsSet;
```
*** 
## Eric's Damage Handling Modification
### edhm_vehicleInit
Initializes EDHM on vehicle, this making it so the vehicle will only be disabled and not destroyed upon full damage. Armor will catch fire and the crew will catch fire aswell.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<vehicle\>] call EMF_fnc_edhm_vehicleInit;  |
| **Parameters:** | vehicle: Object - Vehicle to apply EDHM to. |
| **Return Value:** | None. |

**Examples**
```sqf
[this] call EMF_fnc_edhm_vehicleInit;
```
***
### armorFire
Handles armor on fire for EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<vehicle\>] call EMF_fnc_armorFire;  |
| **Parameters:** | vehicle: Object - Vehicle to set on fire. |
| **Return Value:** | None. |

**Examples**
```sqf
[this] call EMF_fnc_armorFire;
```
***
### handleCameraEffects
Handles visual effects in EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<vehicle\>, \<crew\>, \<playerDamage\>] call EMF_fnc_handleCameraEffects;  |
| **Parameters:** | vehicle: Object - Vehicle to set on fire. |
|  | crew: Array - Vehicle crew to apply effects to. |
|  | playerDamage: Number - EDHM Damage class. |
| **Return Value:** | None. |

**Examples**
```sqf
[this, [p1, p2], 2] call EMF_fnc_handleCameraEffects;
```
***
### handleEffects
Handles explosion effects for EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<vehicle\>, \<Damage\>] call EMF_fnc_handleEffects;  |
| **Parameters:** | vehicle: Object - Vehicle to set on fire. |
|  | Damage: Number - Damage caused by projectile. |
| **Return Value:** | None. |

**Examples**
```sqf
[this, 2500] call EMF_fnc_handleEffects;
```
***
### handleMedical
Handles local unit injuries for EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<playerDamage\>] call EMF_fnc_handleMedical;  |
| **Parameters:** | playerDamage: Number - EDHM damage class. |
| **Return Value:** | None. |

**Examples**
```sqf
[3] call EMF_fnc_handleMedical;
```
***
### handleUnitOnFire
Handles units on fire for EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<Lifetime\>, \<Lifetime\>] call EMF_fnc_handleUnitOnFire;  |
| **Parameters:** | Unit: Object - Unit to set on fire. |
|  | Lifetime: Number - Time in seconds for the unit to be on fire. |
|  | Rolls: Number - How many rolls a player has to do to stop the fire. |
| **Return Value:** | None. |

**Examples**
```sqf
[this, 60, 3] call EMF_fnc_handleUnitOnFire;
```
***
### largeExplosion
Large explosion effect.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Position\>, \<Shockwave\>, \<SurfaceType\>] call EMF_fnc_largeExplosion;  |
| **Parameters:** | Position: Array - PositionATL where the explosion should occur. |
|  | Shockwave: Boolean - If explosion should have a shockwave effect. |
|  | SurfaceType: Number - EDHM surface class. |
| **Return Value:** | None. |

**Examples**
```sqf
[(getPos this), true, 4] call EMF_fnc_largeExplosion;
```
***
### mediumExplosion
Medium explosion effect.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Position\>, \<Shockwave\>, \<SurfaceType\>] call EMF_fnc_mediumExplosion;  |
| **Parameters:** | Position: Array - PositionATL where the explosion should occur. |
|  | Shockwave: Boolean - If explosion should have a shockwave effect. |
|  | SurfaceType: Number - EDHM surface class. |
| **Return Value:** | None. |

**Examples**
```sqf
[(getPos this), true, 4] call EMF_fnc_mediumExplosion;
```
***
### smallExplosion
Small explosion effect.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Position\>, \<Shockwave\>, \<SurfaceType\>] call EMF_fnc_smallExplosion;  |
| **Parameters:** | Position: Array - PositionATL where the explosion should occur. |
|  | Shockwave: Boolean - If explosion should have a shockwave effect. |
|  | SurfaceType: Number - EDHM surface class. |
| **Return Value:** | None. |

**Examples**
```sqf
[(getPos this), true, 4] call EMF_fnc_smallExplosion;
```
***
### postProcess
Handle postprocess effects for EDHM.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<playerDamage\>] call EMF_fnc_postProcess;  |
| **Parameters:** | playerDamage: Number - EDHM damage class. |
| **Return Value:** | None. |

**Examples**
```sqf
[1] call EMF_fnc_postProcess;
```
***
## Miscellaneous gameplay utilities
### restrictedVehicle
This function restricts a given vehicles operator roles (Driver, Gunner and Commander) to playerUnits with a given variablename set as true.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<obj\>, \<VarName\>, \<Text\>] call EMF_fnc_restrictedVehicle;  |
| **Parameters:** | obj: Object - Vehicle to apply restrictions to. |
|  | VarName: String - Variablename to check for on unitNamespace of entered unit. |
|  | Text: String - Text to display upon unit being kicked out of seat. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this, "BMPCREW", "You require a crewman kit to operate this position"] call EMF_fnc_restrictedVehicle;
```
In init field of playerunits that is allowed to operate vehicle:
```sqf
this setVariable ["BMPCREW", true, true];
```
*** 
### repairRearmTrigger
This function will repair and rearm objects passed to it in a KOTH style. Recommended to be used from a trigger, but can be used from anywhere.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<vehicleArray\>, \<allowDamage\>] call EMF_fnc_repairRearmTrigger;  |
| **Parameters:** | vehicleArray: Array of objects - Array of units to try and apply to. |
|  | allowDamage: Boolean - (Optional) when true makes vehicle invincible for the duration of the repair/rearm session. [Default: true] |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**

Trigger
|  |  |
| ------------- | ------------- |
| Activation | Any Player |
| Activation Type | Present |
| Condition | this |
| Server Only| True |
| Repeatable| True |

On Activation
```sqf
[thisList, false] call EMF_fnc_repairRearmTrigger;
```
*** 
### rallyPoint
This function creates a spawnpoint system similar to Squad's rally points. It must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<Cooldown\>, \<PhysicalObject\>] call EMF_fnc_rallyPoint;  |
| **Parameters:** | Unit: Object/Array/String - Unit, Units or role to apply to. |
|  | Cooldown: Number - (Optional) The cooldown between rally placements.[Default: 10] |
|  | PhysicalObject: String - (Optional) classname of the object to use.[Default: "Misc_backpackheap_EP1"] |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[player, 5] call EMF_fnc_rallyPoint;
```
```sqf
["SL", 5, "Vysilacka"] call EMF_fnc_rallypoint;
```
```sqf
[[Unit1, Unit2, Unit3], 15] call EMF_fnc_rallypoint;
```
*** 
### safeStart
This function prevents players from shooting and killing eachother upon mission start until zeus starts the game. It must be run server side (eg. from init.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | call EMF_fnc_safeStart;  |
| **Parameters:** |  |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
call EMF_fnc_safeStart;
```
***
### slingPrimary
This function enables slinging your primary firearm onto your back. It must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>] call EMF_fnc_slingPrimary;  |
| **Parameters:** | Unit: Object/Array/String - Unit, Units or role to apply to. |
| **Return Value:** | None. |

**Examples**
```sqf
["BREACHER"] call EMF_fnc_slingPrimary;
```
***
### tracers
This function adds tracers and/or flashlights to specified units. It must be run serverside (eg. from init.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<ZeusSpawned\>, \<RandomModel\>, \<Flashlight\>, \<Players\>] call EMF_fnc_tracers;  |
| **Parameters:** | Unit: Side/Array/String - Side, Units or role to apply to. [Default: allUnits] |
|  | ZeusSpawned: Boolean - Apply to units spawned in zeus? [Default: false] |
|  | RandomModel: Boolean - use random magazine model or attempt to find one of the same kind. [Default: false] |
|  | Flashlight: Boolean - Add flashlight to unit. [Default: true] |
|  | Players: Boolean - Affect player units aswell. [Default: false] |
| **Return Value:** | None. |

**Examples**
```sqf
// Applies to all opfor units
[east] call EMF_fnc_tracers;
```
```sqf
// Apply to all units and zeus spawned units but don't add flashlight
[allUnits, true, false, false] call EMF_fnc_tracers;
```
***
### unitInvestigate
Have enemy units within x range investigate shots. It must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<InvestigateRadius\>, \<WaypointRadius\>] call EMF_fnc_unitInvestigate;  |
| **Parameters:** | InvestigateRadius: Number - Max range in meters AI will go and investigate shots. [Default: 300] |
|  | WaypointRadius: Number - Radius in meters to place waypoint around player [Default: 15] |
| **Return Value:** | None. |

**Examples**
```sqf
[] call EMF_fnc_unitInvestigate;
```
```sqf
[150, 30] call EMF_fnc_unitInvestigate;
```
*** 
## Miscellaneous utilities
### enhancedAttachTo
This function simplifies and removes some of the requirements needed to sling load cargo. It must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | call EMF_fnc_enhancedAttachTo;  |
| **Parameters:** |  |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
call EMF_fnc_enhancedAttachTo;
```
*** 
### setDate
This function freezes time entirely unlike setting "skipTime 0" which still moves time at a very slow pace. Run this from init.sqf.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | call EMF_fnc_setDate;  |
| **Parameters:** |  |
| **Return Value:** | Nothing |

**Examples**
```sqf
call EMF_fnc_setDate;
```
*** 
### zeusFPS
This function creates a 3D display which will display playerUnits current FPS for ZeusLogicInterfaces. It must be run locally (eg. from initPlayerLocal.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | call EMF_fnc_zeusFPS;  |
| **Parameters:** |  |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
call EMF_fnc_zeusFPS;
```
*** 
### preventProne
Prevent AI Units from going prone in COMBAT mode.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<all\>, \<mixed\>] call EMF_fnc_preventProne;  |
| **Parameters:** | Unit: Object/Array - Unit or units to apply to. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[this] call EMF_fnc_preventProne;
```
```sqf
[[Unit1, Unit2]] call EMF_fnc_preventProne;
```
*** 
### countDown
A function to display a countdown timer for all players.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Time\>, \<Text\>, \<Blocking\>] call EMF_fnc_countDown;  |
| **Parameters:** | Time: Number - Time to countdown in seconds. |
|  | Text: String - Text to display with countdown. |
|  | Blocking: Boolean - (Optional) When true Will block further execution of code until countdown is finished. [Default: false] |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[60, "Weapons hot in: "] call EMF_fnc_countDown;
```
```sqf
[30, "Nuclear meltdown in: ", true] call EMF_fnc_countDown;
hint "Reactor is melting down";
```
***
### slotLimit
Limit a slot by player amount.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Amount\>] call EMF_fnc_slotLimit;  |
| **Parameters:** | Amount: Number - Minimum amount of players before role can be joined. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[5] call EMF_fnc_slotLimit;
```
***
### notZeus
Limit a zeus slots to provided User IDs.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<allowedUIDs\>] call EMF_fnc_notZeus;  |
| **Parameters:** | allowedUIDs: Array - Array of strings of allowed UIDs. |
| **Return Value:** | Boolean - Returns true on success. |

**Examples**
```sqf
[["76561198065818848", "76064198065872865"]] call EMF_fnc_notZeus;
```
***
### getParamValue
Returns a Parameter from an array by key.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Params\>, \<Key\>] call EMF_fnc_getParamValue;  |
| **Parameters:** | Params: Array - Array of Arrays of keys and values. |
|  | Key: String - Key to access from array. |
| **Return Value:** | Any - Returns Value of key. |

**Examples**
```sqf
[[["Param1", "Value1"], ["Param2", 5]], "Param2"] call EMF_fnc_getParamValue;
```
***
### nearestPlayer
Returns the nearest player to unit.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>] call EMF_fnc_nearestPlayer;  |
| **Parameters:** | Unit: Object - Object to use as the root point of search. |
| **Return Value:** | Object - Returns nearest player to Unit. |

**Examples**
```sqf
[this] call EMF_fnc_nearestPlayer;
```
## init functions
Functions that are automatically calledupon mission start.
### setSkill
A function that sets AI skills to use area suppression instead of accurate suppression
### blockTextChat
A function that removes unnecessary radio channels and adds a channel for tentative plans and one for zeus interaction.
### resizeMapMarkers
Keep marker size consistent, can be disabled by client.
