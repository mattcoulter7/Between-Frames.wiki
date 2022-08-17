# RectangleToRayCast
*class/ Inherits from:BoneWeightedBoxController*
        
## Description
This enabled 3D bounds of a 2D face to be calculated.This works by casting rays from Camera.main to each of the 4 edges of a rectangle.
Then, using the Depth and Distance variables, the front and back points can all be calculated along the rays

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|distance|The distance refers to how far on the ray is the first front face|float|
|depth|The depth referes to how far from the front face along the rays is the rear face|float|
|rectanglePoints;|rectanglePoints is a reference to the RectanglePoints component which determine the current point vectors of a Rectangular Prism|RectanglePoints|
            