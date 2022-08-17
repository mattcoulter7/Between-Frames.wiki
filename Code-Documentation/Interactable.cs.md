# Interactable
*class/ Inherits from:MonoBehaviour*
        
## Description
This class allows the developer to configure user interactions with an objectThe interactions are designed to show when the user enter the collider, and hide when the user leaves the collider

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|whoCanInteract|List of string tags for what can interact with the object|List<string>|
|interactions|List of interactions that are possible with the object, i.e. open, break, pet etc.|List<Interaction>|
            