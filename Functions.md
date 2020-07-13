# Functions
This page details the usage of functions and how to call them.

**Contents** 
* [Required Utility Functions](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions/_edit#required-utility-functions)
  * [EMFRoleSet](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#emfroleset)
* [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenal)
  * [kosherArsenalLoad](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenalload)
  * [kosherArsenal](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenal-1)
  * [kosherAmmoBox](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherammobox)
  * [kosherArsenalForce](https://github.com/Tapawingo/Eric-s-Mission-Framework/wiki/Functions#kosherarsenalforce-not-functional)

## Required utility functions
### EMFRoleSet
This function sets the team and squad role of a playerunit, due to how i use EMF in missions it is required for a lot of functions in EMF. it is recommended you run this function for each playable unit in your mission.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Unit\>, \<Role\>, \<Team\>] call EMF_fnc_EMFRoleSet;  |
| **Parameters:** | Unit: Object - Unit to affect. |
|  | Role: String - Unit's Squad Role as defined in the loadout whitelist. |
|  | Team: Number - (Optional) Sets team. |
| **Return Value:** | Nothing |

**Examples**
```sqf
[this, "SL"] call EMF_fnc_EMFRoleSet;
```
```sqf
[this, "MED", 1] call EMF_fnc_EMFRoleSet;
```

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

### kosherArsenal
This function initializes kosherArsenal itself, it must be run locally (eg. from initPlayerLocal.sqf), it is blocking meaning it won't execute any code placed after the function call until the initial spawn arsenal has been exited.

**Syntax**

|  |  |
| ------------- | ------------- |
| **Syntax:** | [\<Light\>, \<ForcePrimary\>] call EMF_fnc_kosherArsenal;  |
| **Parameters:** | Light: Boolean - When true creates a light source at the arsenal to help with visibility. |
|  | ForcePrimary: Boolean - When true will not allow player to exit arsenal unless a primary firearm has been equiped. |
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