# Sound{
*class/ Inherits from:None*
        
## Description
This is a custom sound class that has a name, Audioclip, A mixergroup, volume, pitch, loop boolean, a play on awake bool and an audiosource
## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|name;|This is the name of the sound|string|
|clip;|This is the audio clip of the sound|AudioClip|
|mixerGroup;|This is the mixer group the sound will belong to and be controlled by. This is given on initialisation|AudioMixerGroup|
|volume|This is the volume of the sound|float|
|pitch|This is the pitch of the sound|float|
|loop|This bool will loop the sound when it is enabled.|bool|
|playOnAwake|This bool will play the sound on awake when enabled|bool|
|source;|This holds an audio source of the sound|AudioSource|
            