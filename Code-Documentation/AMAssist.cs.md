# AMAssist
*class/ Inherits from:MonoBehaviour*
        
## Description
This class will handle connecting any sliders to the Audio Manager and the Mixer/Sub-mixer groupsas well as changing the volumes of the BGMs or SFXs according to the changing of the slider values
## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|string|This is the Unity audio mixer for all the sounds and acts as the main volume|const|
|string|This constant string holds the name of the sub-mixer group for all the SFXs|const|
|ensures|This method will change the sub-group mixer value to a log number that never reaches 0.|//This|
|ensures|This method will change the sub-group mixer value to a log number that never reaches 0.|//This|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|SetMusicVolume|||**value**: This is the the user wishes the music to be changed to|void|
|SetSFXVolume|||**value**: This is the the user wishes the SFX to be changed to|void|
|SaveSettings|This method saves the settings of the BGM and SFX sliders and volumes to carry over between scenes and game sessions.|||void|
|InitBGMVol|This method initialises the BGM slider value to whatever is saved in the BGMPref|||void|
|InitSFXVol|This method initialises the BGM slider value to whatever is saved in the SFXPref|||void|
|UpdateBGMVol|This method gives a value to the AM which will be used to change all the BGM volumes accordingly||**value**: This is the value which will be passed to the AM|void|
|UpdateSFXVol|This method gives a value to the AM which will be used to change all the SFX volumes accordingly||**value**: This is the value which will be passed to the AM|void|
            