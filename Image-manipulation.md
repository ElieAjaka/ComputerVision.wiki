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

