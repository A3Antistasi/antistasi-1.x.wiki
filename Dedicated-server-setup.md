Work in progress..

# Multiplayer notes
By default mission will load previous session unless differently specificated in mission parameters

Select the mission, at role selection page there is a button named **parameters** where you can change:
- Fresh start: turn it on to start a new campaign
- Membership: turn it"off to disable membership rules
- Switch Commander: turn it on to allow switching commander every 15 min based on rank.

**Make permanent memberlist**:

Create this file on the server: \Arma3\A3Antistasi\memberlist.txt

fill it with steam ids of players separated by warping

***

# Mods

## Edit parameters (ACE and others)
_by Alex-Triada_
Edit **config.cfg**
forcedDifficulty = "Custom";
// MISSIONS CYCLE
class Missions
{
	
	class Antistasi
	{
		template = "Antistasi.Altis";
		difficulty = "Custom"; // "Recruit", "Regular", "Veteran", "Mercenary"
			class Params
			{
				// Настройки миссии
				AS_param_onlyPermanentMembers = 0;
				AS_param_tkPenalty = 1;
				ace_map_BFT_ShowPlayerNames = 0;
				ace_medical_increaseTrainingInLocations = 1;
				ace_microdagr_mapDataAvailable = 1;
				ace_repair_repairDamageThreshold_engineer = 0.5;
				ace_medical_medicSetting_basicEpi = 1;
			};
	};
};

missionWhitelist[] = {Antistasi.Altis};


## Syncronize TFAR fequencies
_by Alex-Triada_
1. Login as admin, select the mission, before continue (to the role selection)
2. When you see [this](https://steamuserimages-a.akamaihd.net/ugc/893267009192996078/33B5A86B63BF29B30BDBD6DB0F25CBE0B07DF533/?interpolation=lanczos-none&output-format=jpeg&output-quality=95&fit=inside%7C2048%3A1152&composite-to=*,*%7C2048%3A1152&background-color=black)
3. Press CONFIGURE ADDONS bottom left, select what you prefer and set overwrite mission like shown [here](https://steamuserimages-a.akamaihd.net/ugc/893267009192996826/6FDEEF2CDE8B4781CECB5F200449678299024692/?interpolation=lanczos-none&output-format=jpeg&output-quality=95&fit=inside%7C2048%3A1152&composite-to=*,*%7C2048%3A1152&background-color=black)
4. press OK

