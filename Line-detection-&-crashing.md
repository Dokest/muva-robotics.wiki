# Line detection
Currently I am using a color filter to detect the red line that the car has to follow. To do so, the camera view is converted into HSV and then a color filter looking for red saturated hue is applied. The result is the following image:

![color_filter (Small)](https://github.com/Dokest/muva-robotics/assets/35165785/a5e11db1-b205-497d-9668-8cd3fafc8edb)

Over the color filter, I have chosen a "height" (*y* coordinate on the image) over which to detect the road. At that height I look for the first max value, which is going to correspond with the left side of the detected line, then I detect the right side of the detected line looking for the next min value. When the two points are detected I can easily calculate the middle of those two points. The resulting middle point looks like this:

![show_target_point (Small)](https://github.com/Dokest/muva-robotics/assets/35165785/1258bb68-d8d2-40ef-814f-7962d48ad538)

The image also contains the debug information about the velocity and the steering of the car.

I also implemented a naive velocity and steering algorithm that handles straight lines correctly, but crashes on the first curve. I am waiting for the PID lesson before I try to implement a more complex logic to handle the curve.
