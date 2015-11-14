# November 14, 2015

We had our first meeting discussing what an equation to control how to steer with the articulated steering system chassis team is designing.

We found through geometry and trigonometry that the angular velocity (the radians per time traveling around the circle) is equal to the tangential speed we want at the center of the circle (ds/dt given by the y-axis input) times a large equation:

dθ/dt = ds/dt * sin^2(θ)/[a * (sin(θ) - θ) * (cos(θ) + 1)]

By the definition of radians:

ds/dt = dθ/dt * k

If the distance from the center of the turning circle is k, then the distance from the inner wheels to the center of the turning circle is (k - L/2) where L is the distance between the wheels. The distance from the center of the turning circle to the outer wheels is (k + L/2).

So the speed of the inner wheels can be represented by:

di/dt = dθ/dt * (k - L/2) = ds/dt - (dθ/dt * L/2)

For the outer wheels, it becomes +, not -.

do/dt = dθ/dt * (k + L/2) = ds/dt + (dθ/dt * L/2)