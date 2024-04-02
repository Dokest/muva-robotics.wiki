# Introduction
The assignment consists in the creation of an algorithm to 3D reconstruct a scene from a stereo set of cameras.

# Overview
The problem has been solved utilizing Canny to extract interesting points to reconstruct, patches comparison have been done using SAD (Sum of absolute differences), and 2D point intersection.

# Steps
The stereo pair is obtained utilizing the `HAL.getImage` function and then converted into float64 and normalized into a (0, 1) range instead of the usual (0, 255). The conversion and normalization is necessary as the SAD algorithm that will be used later can (and will) overflow.

Before doing the normalization and transformation, borders are extracted from the left image using the Canny algorithm. This border image will be used to obtain interesting points to reconstruct from.

The reconstruction begins then when a border pixel is encountered. First, the algorithm generates a patch of size (11, 11) around the border pixel (in the color image) and searches for that patch in the right image. To do so, the algorithm creates patches of the same size on the same horizontal line (_see Note 1_), and then compares the left and right patches using SAD. The algorithm is only interested in the x coordinate where the less minimum difference between the patches is found. This x coordinate represents the most likely place where the patch is in the right image.
After a match is found, the algorithm can backproject both the left pixel coordinates and the right pixel coordinates back into 3D in the scene space.

Now is time to triangulate the position, to do so, and because of _Note 1_, the algorithm is capable of ignoring the Y plane, and so, the intersection can be calculated in 2D. This drawing should help understand that if you see the points from above, the intersection happens in 2D, and so the Y plane can be ignored.

![Top view](https://github.com/Dokest/muva-robotics/assets/35165785/87af4051-9063-4298-94f9-a0482ae3d354)

After the intersection is calculated, an intersection point is obtained. This intersection point is then scaled and reconstructed back into a 3D point getting the X and Z from the intersection point, and the Y coordinate of the 3D points.


#### Note 1:
The setup provided with the stereo image is canonical, and so, a interest point in the left will have the same Y coordinate in the right image. As shown in the image below. 
![stereo](https://github.com/Dokest/muva-robotics/assets/35165785/e6a8828b-3e3f-4b57-b735-1d46654628cb)

# Results
The result ([video](https://urjc-my.sharepoint.com/:v:/g/personal/j_morenof_2019_alumnos_urjc_es/Eep0511tD95Mgl6dQOcr8iYBCygCap0M3KK1VvybVSf1dw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0i2BYT)) is a 3D reconstruction of the problem. As it can be seen in the images, different points have different depths in the 3D projection.

![result-front](https://github.com/Dokest/muva-robotics/assets/35165785/e1e12ee5-5660-42a8-9cc8-09365ab4c403)
![result-side](https://github.com/Dokest/muva-robotics/assets/35165785/e1c30f77-fbd8-425c-82e1-dcdacf496812)
![result-other-side](https://github.com/Dokest/muva-robotics/assets/35165785/45071118-5320-45aa-acbe-b0f44dda3edb)


As it can be seen, points are displaced in the Z coordinate based on the estimation of the depth of the pixel.
> Some of the points are misplaced in the images and not the video, that is because the latter was recorder after a fix was introduced to remove points that are too close to the camera.


