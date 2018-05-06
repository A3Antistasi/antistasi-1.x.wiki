Work in progress..

# Multiplayer notes
By default mission will load previous session unless differently specificated in mission parameters

Select the mission, at role selection page there is a button named **parameters** where you can change:
- Fresh start: turn it on to start a new campaign
- Membership: turn it"off to disable membership rules
- Switch Commander: turn it on to allow switching commander every 15 min based on rank.
- Enable teamkill punishment (it will send the aggressor to the sea for 60 seconds.
- Import a save from Persistent Save to Inidibi2
- Import a inidibi2 save to Persistent Save.

Some of theese parameters can be forced by default, some paragraphs below you can find how to

## Make permanent memberlist

Make your server with (some server host don't let you edit this line, instead you can flag the option somewhere)

     allowedFilePatching = 1;


Create this file on the server: \Arma3\A3Antistasi\memberlist.txt

fill it with steam ids of players separated by warping, this is an example of the .txt file

     76561198005296652
     76561198005296652
     76561198005296652
     76561198005296652


***

## Edit **config.cfg** to force default parameters and difficulty
_by Alex-Triada_

        
     class Antistasi
     {
	     template = "Antistasi.Altis";  //  <-- name this as the .pbo name, remember to update this when you update version!
	     difficulty = "Custom"; // "Recruit", "Regular", "Veteran", "Mercenary"
		     class Params
		     {
			     // Настройки миссии
			     AS_enableSwitchComm = 0; //1 = commander change every 15 min
                             AS_enableServerMember = 1; //0 = membership disabled
                             AS_param_tkPenalty = 0; //1 = for pubblic server, the teamkiller go to the ocean for 1 min, it prevent the guy to loot your stuff. enable only if really needed.
                             AS_param_onlyPermanentMembers = 1; //Only permanent members are allowed to be commander at start
			     AS_enableVCOM = 0; //1 to enable, strongly not reccomended.
                             AS_autosave = 0; //1 = autosave enabled, every hour it auto-persistent save
                             
		     };
     };

if you don't want to force parameters you can simply use theese lines
     
     forcedDifficulty = "Custom";
     missionWhitelist[] = {}; //here you can add the name of Antistasi mission .pbo (example: Antistasi_1_7_19B7.pbo) to make the only mission to be selected.

## Edit **arma3.ArmA3Profile**
     {
	defaultPreset="custom";
	class CustomDifficulty
	{
		class Options
		{
			reducedDamage=0;
			groupIndicators=1;
			friendlyTags=0;
			enemyTags=0;
			detectedMines=0;
			commands=0;
			waypoints=0;
			weaponInfo=1;
			stanceIndicator=1;
			staminaBar=1;
			weaponCrosshair=0;
			visionAid=0;
			squadRadar=0;
			thirdPersonView=1;
			cameraShake=1;
			scoreTable=0;
			deathMessages=1;
			vonID=0;
			mapContent=0;
			autoReport=0;
			multipleSaves=0;
		};
		aiLevelPreset=3;
	};
	class CustomAILevel
	{
		skillFriendly=1;
		skillEnemy=1;
		precisionFriendly=0.60000002;
		precisionEnemy=0.60000002;
	};
     };

## Setup ACE 

Before press "continue" when you see the map preview, hit Addons Options bottom left, so you can set them as you like

During the game, escape, config, addons options and you can change them there too, however, changing during the mission require some knowledge on possible major changes like ACE medical system.

## Syncronize TFAR fequencies
_by Alex-Triada_
1. Login as admin, select the mission, before continue (to the role selection)
2. When you see [this](https://steamuserimages-a.akamaihd.net/ugc/893267009192996078/33B5A86B63BF29B30BDBD6DB0F25CBE0B07DF533/?interpolation=lanczos-none&output-format=jpeg&output-quality=95&fit=inside%7C2048%3A1152&composite-to=*,*%7C2048%3A1152&background-color=black)
3. Press CONFIGURE ADDONS bottom left, select what you prefer and set overwrite mission like shown [here](https://steamuserimages-a.akamaihd.net/ugc/893267009192996826/6FDEEF2CDE8B4781CECB5F200449678299024692/?interpolation=lanczos-none&output-format=jpeg&output-quality=95&fit=inside%7C2048%3A1152&composite-to=*,*%7C2048%3A1152&background-color=black)
4. press OK

