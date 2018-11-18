RGB - additive colour model that generates colours by combining blue, green and red as well as different intensities and brightness. In CV use 8-bit colour depths

HSV - Hue, Saturation, Value/Intensity, HSV is a colour space that attempts to represent colours the way humans perceive it, it stores colour info in a cylindrical representation of RGB colour points.

H: 0 - 180; S: 0 - 255; V: 0 - 255;
 
CMYK - Usually whats in printers (k being black)

OpenCV uses RBG as its base setting actual order in array is BGR

When converting to Gray scale from RGB we are changing it from a 3d array to a 2d array.

OpenCV 'split' function splits image into each colour index 

image.shape[:2] - this will take the first 2 elements within the shape array

Fonts within openCV
- FONT_HERSHEY_SIMPLEX, FONT_HERSHEY_PLAIN
- FONT_HERSHEY_DUPLEX, FONT_HERSHEY_COMPLEX
- FONT_HERSHEY_TRIPLEX, FONT_HERSHEY_COMPLEX_SMALL
- FONT_HERSHEY_SCRIPT_SIMPLEX
- FONT_HERSHEY_SCRIPT_COMPLEX