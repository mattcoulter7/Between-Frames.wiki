# CinematicBarDebug
*class/ Inherits from:MonoBehaviour*
        
## Description
This class is responsible for showing debug information related to theCinematic Bars for debug purposes only

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|logBottomBack|Draws lines from camera to the back bottom 2 points of the bars|bool|
|top;|Reference to the Top Cinematic Bar Target gameObject|GameObject|
|bottom;|Reference to the Bottom Cinematic Bar Target gameObject|GameObject|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|GetMiddlePoint|Calculates the point inbetween two inner middle points of both cinematic bars|The Vector3 of middle point between inner points of the cinematic bars||Vector3|
            