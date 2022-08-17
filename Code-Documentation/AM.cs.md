# AM
*class/ Inherits from:MonoBehaviour*
        
## Description
This Audio Manager class holds all the sound effects in the game.It also holds the methods to play the sound effects and the audio mixer groups 
## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|readonly|String to save key for setting initial sound settings upon first play|static|
|readonly|String to save key for saving BGM vol settings|static|
|readonly|String to save key for saving SFX vol settings|static|
|AM|This makes the AM a singleton|static|
|musicMixerGroup;|The mixer group for all music tracks|AudioMixerGroup|
|sfxMixerGroup;|The mixer group for all SFX tracks|AudioMixerGroup|
|stepSounds;|This is seen in the inspector for testing purposes. It checks which footstep sounds arebeing put in the new array to be played later|List<Sound>|
|BGM;|Sound array for all the background music in the game|Sound[]|
|sounds;|Sound array for all the sound effects in the game/summary>|Sound[]|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|setBGMLevel|This method sets the BGM level||**value**: contains the number from the BGM vol slider which will change all the BGM track volumes|void|
|setSFXLevel|This method sets the SFX level||**value**: contains the number from the SFX vol slider which will change all the SFX track volumes|void|
|OnSceneLoad|This runs a method when the scene loads in game|||void|
|UpdateBGMVol|This method updates all the tracks' volume in the BGM array|||void|
|UpdateSFXVol|This method updates all the tracks' volume in the SFX array|||void|
|PlayBGM|This method finds the specific BGM to play from the array, stops any other tracks, then plays the desired track||**name**: This is the specific string that carries the name of the track to play|void|
|PlaySFX|This method finds the specific SFX to play from the array, then plays the desired track||**name**: This is the specific string that carries the name of the track to play|void|
|StopSFX|This method finds the specific track within the array to stop||**name**: This is the specific string that carries the name of the track to stop|void|
|PauseSFX|This method finds the specific track within the array to pause||**name**: This is the specific string that carries the name of the track to pause|void|
|PauseAllSFX|This method pauses all the tracks in the SFX array|||void|
|GetSFX|This method returns a Sound object with the desired name. Returns null if nothing found|Returns a Sound object with the desired name. Returns null if nothing found|**name**: The name of the SFX to return|Sound|
|PlayFadeIn|This method was intended to fade in a SFX track||**name**: This is the name of the track to fade in and play|void|
|StopFadeOut|This method was intended to fade out a SFX track||**name**: This is the name of the track to fade out and stop|void|
|PlayFootsteps|This plays a random range of footstep sounds. Consider making it able to play a range of whatever sounds|||void|
|highPassFilter|Effects changing for sfx. Was intended for something....|||void|
            