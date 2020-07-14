# Functions Documentation
This page details the usage of functions and how to call them.

**Contents** 
* [**Required Utility Functions**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#required-utility-functions)
  * [EMFRoleSet](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#emfroleset)
* [**kosherArsenal**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenal)
  * [kosherArsenalLoad](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenalload)
  * [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenal-1)
  * [kosherAmmoBox](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherammobox)
  * [kosherArsenalForce](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#kosherarsenalforce-not-functional)
* [**Limited Respawns**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawns)
  * [limitedRespawns](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawns-1)
  * [limitedRespawnsSet](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#limitedrespawnsset-not-functional)
* [**Miscellaneous gameplay utilities**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#miscellaneous-gameplay-utilities)
  * [restrictedVehicle](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#restrictedvehicle)
  * [repairRearmTrigger](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#repairrearmtrigger)
  * [rallyPoint](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#rallypoint)
  * [safeStart](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#safestart)
  * [chemical](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#chemical)
* [**Miscellaneous utilities**](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#miscellaneous-utilities)
  * [enhancedAttachTo](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#enhancedattachto)
  * [setDate](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#setdate)
  * [zeusFPS](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#zeusfps)
  * [preventProne](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#preventprone)
  * [countDown](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Function-Documentation#countdown)
*** 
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
| **Return Value:** | Nothing |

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
| **Return Value:** | Nothing |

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
| **Return Value:** | Nothing |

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
| **Return Value:** | Nothing |

**Examples**
```sqf
[this] call EMF_fnc_kosherAmmoBox;
```
*** 
### kosherArsenalForce !!!not functional!!!
This function forces the player into a arsenal similar to the initial spawn arsenal created with [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenal-1)

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>] call EMF_fnc_kosherArsenalForce;  |
| **Parameters:** | obj: Object - Unit to apply the arsenal to. |
| **Return Value:** | Nothing |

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
| **Syntax:** | [\<amount\>] call EMF_fnc_limitedRespawns;  |
| **Parameters:** | amount: Number - Amount of respawns available for unit. |
| **Return Value:** | Nothing |

**Examples**
```sqf
[5] call EMF_fnc_limitedRespawns;
```
```sqf
if (player getVariable ["unitTeamRole", 0] == 1) then {
    [2] call EMF_fnc_limitedRespawns;
} else {
    [4] call EMF_fnc_limitedRespawns;
};
```
*** 
### limitedRespawnsSet !!!not functional!!!
This function sets the amount of respawns, it's a utility incase the zeus sees a need to add more respawns for a player.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<obj\>, \<amount\>] call EMF_fnc_limitedRespawnsSet;  |
| **Parameters:** | amount: Number - Amount of respawns available for unit. |
|  | obj: Object - Unit to apply it to. |
| **Return Value:** | Nothing |

**Examples**
```sqf
[this, 5] call EMF_fnc_limitedRespawnsSet;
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
| **Return Value:** | Nothing |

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
| **Return Value:** | Nothing |

**Examples**

Trigger
|  |  |
| ------------- | ------------- |
| Activation | Any Player |
| Activation Type | Present |
| Condition | this |
| Server Only| \* |
| Repeatable| \* |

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
| **Syntax:** | [\<Unit\>, \<Cooldown\>] call EMF_fnc_rallyPoint;  |
| **Parameters:** | Unit: Object - Unit to apply to. |
|  | Cooldown: Number - (Optional) The cooldown between rally placements.[Default: 10] |
| **Return Value:** | Nothing |

**Examples**
```sqf
[player, 5] call EMF_fnc_rallyPoint;
```
```sqf
if (player getVariable ["unitSquadRole", "RFL"] == "SL") then
{
	[player, 5] call EMF_fnc_rallypoint;
};
```
*** 
### safeStart
This function prevents players from shooting and killing eachother upon mission start until zeus starts the game. It must be run server side (eg. from init.sqf).

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | call EMF_fnc_safeStart;  |
| **Parameters:** |  |
| **Return Value:** | Nothing |

**Examples**
```sqf
call EMF_fnc_safeStart;
```
*** 
### chemical
This function is ass don't use it.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<MOPPLevel\>, \<safeStart\>] call EMF_fnc_chemical;  |
| **Parameters:** | Unit: Object - Unit to apply to. |
|  | MOPPLevel: Number - Level of protection needed, possible values are: [0, 1, 2] |
|  | safeStart: Boolean - (Optional) When true prevents player from being affected by the gas until game start. [Default: false] |
| **Return Value:** | Nothing |

**Examples**
```sqf
[player, 0, false] call EMF_fnc_chemical;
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
| **Return Value:** | Nothing |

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
| **Return Value:** | Nothing |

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
| **Parameters:** | all: Boolean - Apply to all existing AI Units. |
|  | mixed: Object/Array - if all is false unit to affect, if all is true an array of units to affect or leave empty for all units. |
| **Return Value:** | Nothing |

**Examples**
```sqf
[false, this] call EMF_fnc_preventProne;
```
```sqf
{
    if (!isPlayer _x) then {
        [false, _x] call EMF_fnc_preventProne;
    };
} forEach allUnits;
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
| **Return Value:** | Nothing |

**Examples**
```sqf
[60, "Weapons hot in: "] call EMF_fnc_countDown;
```
```sqf
[30, "Nuclear meltdown in: ", true] call EMF_fnc_countDown;
hint "Reactor is melting down";
```