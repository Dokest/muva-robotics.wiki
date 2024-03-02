# Log 1: Line detection & crashing
Currently I am using a color filter to detect the red line that the car has to follow. To do so, the camera view is converted into HSV and then a color filter looking for red saturated hue is applied. The result is the following image:

![color_filter (Small)](https://github.com/Dokest/muva-robotics/assets/35165785/a5e11db1-b205-497d-9668-8cd3fafc8edb)

Over the color filter, I have chosen a "height" (*y* coordinate on the image) over which to detect the road. At that height I look for the first max value, which is going to correspond with the left side of the detected line, then I detect the right side of the detected line looking for the next min value. When the two points are detected I can easily calculate the middle of those two points. The resulting middle point looks like this:

![show_target_point (Small)](https://github.com/Dokest/muva-robotics/assets/35165785/1258bb68-d8d2-40ef-814f-7962d48ad538)

The image also contains the debug information about the velocity and the steering of the car.

I also implemented a naive velocity and steering algorithm that handles straight lines correctly, but crashes on the first curve. I am waiting for the PID lesson before I try to implement a more complex logic to handle the curve.

# Log 2: Introducing PD
As a first approximation to a real solution, I have implemented a simple PD for the steering while keeping the velocity somewhat constant (can only go lower when the car does not find the line).

I have a found a pair of _Kd_ & _Ke_ that allows the car to finish the circuit at velocity 2 with a bit of line-loss in some curves. This is the first time the car has been able to finish the circuit, so it's already a huge advancement.

The car can also finish the circuit at velocity 1 much more stably, but also takes too much time.

At velocity 3, the car does not seem to be able to pass through the tight curves at the end of the circuit while keeping the 3 speed, it lowers to 1.5 and then finishes.

I have also added the normalized error to the debug screen, so it becomes easier to tweak the values of the PD.
![debug_info (Custom) (1)](https://github.com/Dokest/muva-robotics/assets/35165785/b9400402-89b6-4e4e-a469-eb46c83ef4cf)

The height at which the line detection is done has been lowered, so the decisions the car makes are more short term.

# Log 3: Using two PDs
I have added an extra PD for the velocity control, and also adjusted the steering PD so it is a bit less wobbly on curves. With all these additions, the car can finish the circuit on ~170s (based on the top right counter).

The way the velocity PD works is by having a base velocity applied before the PD. The PD is applied as a subtraction based on the absolute error, I only care about the absolute of the error as it does not matter the direction of the error, I only care about the magnitude.

The car is able to finish the circuit with a base velocity of 3 while not going perfectly over the line in the corners. Although it seems more stable that in the **log 2** at 3 velocity (without the velocity PD).

# Log 4: Improving times
After a lot of tweaking, the car is able to complete multiple circuits at a decent base speed of 4.5m/s. To do so, the steering and the velocity PD have been greatly adjusted (multiple hours of tweaks) that enable the car to handle curves with just a bit a wobbliness.

Because of my way of finding the error (_centroid_ of the line), I can manually adjust how far the car can detect this error. This distance value has also been adjusted to improve the responsiveness of the car.

## Delayed initialization
Also, a trick has been implemented so the car does not start up with a frame of the last run (as this sometimes caused the car to go detect a lot of error before even beginning).

Before the controller begins controlling the car, at least two full seconds must pass. This gives enough time for the simulation to place the car in the starting line, and makes sure the initialization is always correct.

This trick is implemented inside the loop as this:
```python
    if total_time < 2:
      total_time += delta_time # Accumulate the time
      apply_velocity_and_direction(0, 0) # Make sure the car is stopped
      
      GUI.showImage(camera) # Show the camera view
    else:
      # Handle controller
```

The `total_time` variable is a accumulator of the simulation time (the `delta_time` (*dt*) in the PD formula), as soon as the `total_time` variable reaches more than 2 seconds, the controller will run and the car will start to move.

The current times in each circuit are (in simulation time):
* Simple: 1.17 minutes
* Montmelo: 2.55 minutes
* Nürburgring: 2.15 minutes

> This trick adds an extra two seconds to the simulation time in all circuits, the delay time can be lowered if desired.


# Log 5: Final adjustments
These are the finals tweaks made to the controller to achieve the result shown in my [OneDrive video's folder](https://urjc-my.sharepoint.com/:f:/g/personal/j_morenof_2019_alumnos_urjc_es/EgMtvJkCSf9OsoLQPlJPt7QB6tnb2pfIwcl58JxvZhGYAg?e=c0hssR). All the videos are made with the same code running, the folder includes videos of:
- Simple map:
    - Normal
    - Reversed
    - Initialization looking at a side
- Montmelo
- Nürburgring

The distance at which the controller looks to has been moved further, this together with some minor adjustments to the steering PD have greatly improved the smoothness of turning.

## Steering Stabilization
A *delayed* dead zone has also been implemented to reduce wobbliness in corners. This *delayed* dead zone works by detecting when the car has maintained a *low error* during at least one second, if so, the steering is set to zero. If not, the steering is calculated using the PD. The *delay* is necessary as the car would otherwise create a zigzag-like movement over long straight sections, and it would wreck on curves, as the steering would be set to zero in each instance of low error, creating over-the-line uncontrolled straight behaviour (zigzag).

