# CameraEdgeProjection
*class/ Inherits from:MonoBehaviour*
        
## Description
This component is responsible calculating the edge points and corner pointsof the screen based on angles and origins.

This script is no longer used.

## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|getProjection|Calculates the screen intersection based an origin and an angle|World position in line with the edge of the screen|**origin**: The world position where the angle is calculated from, **degrees**: The angle in degrees where the projection happens. 0 degrees is twoards the right, like a unit circle|Vector3|
|roundVectorToViewportCorner|Rounds an angle to a Viewport Vector3 corner position|Vector3 representing viewport corner|**basedOnAngle**: the angle in degrees from the center of the screen, **flip**: True will grab the corner before the angle. False will grab the corner after the angle (anti-clockwise)|Vector3|
|roundVectorToViewportCorner|Gets the viewport corner position based on an edge viewport position|Vector3 representing viewport corner|**relativePosition**: the Viewport position that lies on an edge, **flip**: True will grab the corner before the point. False will grab the corner after the point (anti-clockwise)|Vector3|
|getCornerFromAngle|Get a Vector3 viewpoint position based off of an angle of the origin of the screen|Vector3 representing viewport corner|**degrees**: The angle where 0 is right|Vector3|
            