2 types of transforms in computer vision.

Affine & Non-Affine

Affine transformations include 

- Scaling

- Rotation

- Translation

Non-Affine transformations also known as 
projective Transform and also called homography
The non-affine or projective transformation
does not preserve parallelism, length, and angle. it does
however preserve collinearity and incidence.

collinearity - all the points on one line will remain on that line 

for image translations usually use cv2.warpAffine to implement these transformations

Translation Matrix
#        |1 0 Tx|
#        |0 1 Ty|

Rotation Matrix

            |cos0 -sin0|

M = 

            |sin0 cos0|

0 - the angle of rotation

openCv does scaling and rotation at the same time

cv2.getRotationMatrix2D(rotation_center_x, rotation_center_y, angle of rotation, scale)

can also use cv2.transpose 

this will rotate 90 deg at a time
