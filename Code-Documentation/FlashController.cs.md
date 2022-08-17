# FlashController
*class/ Inherits from:MonoBehaviour*
        
## Description
This class handles trigger the flash based on user inputIt also controls the time in between flash

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|flash;|Reference to the flash class which handles to UI|Flash|
|timeBetweenFlash|Controls how long you have to wait in between flashes (seconds)|float|
|onFlash;|Custom UnityEvent for what happens when the flash occurs (such as playing a flash sound)|UnityEvent|
            