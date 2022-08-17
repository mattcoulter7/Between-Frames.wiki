# BoneWeightedBoxController
*class/ Inherits from:MonoBehaviour*
        
## Description
This class is responsible for controlling point position of a Bone Weighted mesh
## Enums
|Enum|Description|
|-----------|-----------|
|PointGroup|Enum used for grouping points together|
            
## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|bottomLeftBack;|The Transform component reference of Bone Weight Bottom Left Back|Transform|
|bottomRightBack;|The Transform component reference of Bone Weight Bottom Right Back|Transform|
|bottomLeftFront;|The Transform component reference of Bone Weight Bottom Left Front|Transform|
|bottomRightFront;|The Transform component reference of Bone Weight Bottom Right Front|Transform|
|topLeftBack;|The Transform component reference of Bone Weight Top Left Back|Transform|
|topRightBack;|The Transform component reference of Bone Weight Top Right Back|Transform|
|topLeftFront;|The Transform component reference of Bone Weight Top Left Front|Transform|
|topRightFront;|The Transform component reference of Bone Weight Top Right Front|Transform|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|ShiftPoint|Moves a single point on the bone weighted mesh by an amount||**point**: The Transform bone, **amount**: The Vector3 offset amount (summed with the current position)|void|
|ShiftPoints|Moves multiple points on the bone weighted mesh by the same amount||**points**: The Array of Transform bones, **amount**: The Vector3 offset amount (summed with the current position of each bone)|void|
|ShiftGroup|Moves an entire group of points on the bone weighted mesh by the same amount||**points**: The PointGroup face, **amount**: The Vector3 offset amount (summed with the current position of each bone)|void|
            