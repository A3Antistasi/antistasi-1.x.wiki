Add self to membersPool, assign as the commander (local)
```
membersPool pushBackUnique (getPlayerUID player); publicVariable "membersPool";
Slowhand = player; publicVariable "Slowhand";
```

Teleport player to the spectator camera position2D(local)
```
_coords = positionCameraToWorld [0,0,0];
_coords deleteAt 2;
player setpos _coords;
```
Delete vehicles, units in `_radius` of spectator camera(local)
```
[] spawn {
	_coords = positionCameraToWorld [0,0,0];
	_radius = 100;

	_list = _coords nearEntities [["AllVehicles"], _radius];
	{
		deleteVehicle _x;
	}forEach _list;

	sleep 1;
	_list = _coords nearEntities [["man"], _radius];
	{
	if!(_x in allPlayers)then{ deleteVehicle _x;};
	}forEach _list;
};
```
Enable UPSMON markers(server, HC)
```
UPSMON_Debug = 1;
```

Disable UPSMON markers and delete them from map (server, HC)
```
UPSMON_Debug = 0;
{
  private "_a";
  _a = toArray _x;
  _a resize 4;
  if (toString _a in ["mPos", "dest", "trk_"]) then {
    diag_log str _x;
	 deleteMarker _x;
  }
} forEach allMapMarkers;
```
ACE full heal self(local)
```
[player, player] call ace_medical_fnc_treatmentAdvanced_fullHeal;
```
Disable damage, disable agression(local)
```
player allowDamage false; player setCaptive true;
```
Gather performance info from server and all clients(excluding self) to RPT (local)
```
{
 private _str = format["clientOwner: %1, Server:%2, Dedicated:%3, interface:%4, player:%5, FPS:%6", clientOwner, isServer, isDedicated, hasInterface, name player, diag_fps];
 
 [
  [diag_activeScripts, diag_activeMissionFSMs, diag_activeSQFScripts, _str],
  {
   params["_scr","_fsms","_sqfs", "_str"];
   diag_log format["vvvvvvvvvv#     %1     #vvvvvvvvvv", _str];
   diag_log format["Scripts:%1", _scr];
   {diag_log format["FSM:%1", _x];}forEach _fsms;
   {diag_log format["SQF:%1", _x];}forEach _sqfs;
   }
 ]
 remoteExec ["call", remoteExecutedOwner];
}
remoteExec ["call", 0];
```