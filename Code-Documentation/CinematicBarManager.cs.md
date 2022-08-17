# CinematicBarManager
*class/ Inherits from:MonoBehaviour*
        
## Description
This class is responsible for holding all of the variables for thetransformations applied to CinematicBar

This class by itself does not perform any transformations,
but instead they are observed by CinematicBar

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|_rotation|The raw rotation value|float|
|rotation|The _rotation after it has been limited by min and max|float|
|rotationSnapped|The rotation after it has been snapped by rotationSnap|float|
|enableRotationSnapping|Rounds the rotation to an interval if true|bool|
|rotationSnap|The rounded interval for rotation|float|
|enableRotationLimit|Clamps the rotation -maxRotation and maxRotation if true|bool|
|maxRotation|The maxRotation if enableRotationLimit is true|float|
|_offset|The raw offset value|Vector2|
|offset|The _offset after it has been limited by min and max|Vector2|
|offsetSnapped|The offset after it has been snapped by offsetSnap|Vector2|
|enableOffsetSnapping|Rounds the offset to an interval if true|bool|
|offsetSnap|The rounded interval for offset in terms of x and y|Vector2|
|enableOffsetLimit|Clamps the rotation minOffset and maxOffset if true in terms of x and y|bool|
|minOffset|The minOffset if enableOffsetLimit is true in terms of x and y|Vector2|
|maxOffset|The maxOffset if enableOffsetLimit is true in terms of x and y|Vector2|
|_distance|The raw distance value|float|
|distance|The _distance after it has been limited by minDistance and maxDistance|float|
|normalizedDistance|The distance as a proportion to the max (used for non-linear scaling)|float|
|distanceSnapped|The distance after it has been snapped by distanceSnap|float|
|enableDistanceLimit|Clamps the distance minDistance and maxDistance if true|bool|
|minDistance|The minimum distance value|float|
|maxDistance|The maximum distance value|float|
|enableDistanceSnapping|Rounds the distance to distanceSnap if true|bool|
|distanceSnap|The rounded interval for distance|float|
|maintainPlayableArea|Keeps the inside distance the same if true, otherwise keeps the length of the bar from edge of the screen the same|bool|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|SetOffset|Setter for offset (dedicated helped function for Unity inspector binding)||**value**: The new value|void|
|SetDistance|Setter for distance (dedicated helped function for Unity inspector binding)||**value**: The new value|void|
|SetRotation|Setter for rotation (dedicated helped function for Unity inspector binding)||**value**: The new value|void|
            