# PlayerKiller
*class/ Inherits from:MonoBehaviour*
        
## Description
This class handles determining if a player is killed by configuring kill conditions
## Subclasses
|Subclass|Description|
|-----------|-----------|
|KillCondition|Determines how far an object needs to be within a collider for a kill to occur|
            
## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|killConditions|The list of kill conditions which will trigger a kill if any one of them are true|List<KillCondition>|
|onKill;|Unity Event for what else will happen on kill such as a death sound playing|UnityEvent|
|dead;|True if the player is dead|bool|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|Reset|Sets dead back to false|||void|
            