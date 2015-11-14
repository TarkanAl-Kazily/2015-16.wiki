# November 14, 2015

We had our first meeting discussing what an equation to control how to steer with the articulated steering system chassis team is designing.

We found through geometry and trigonometry that the angular velocity (the radians per time traveling around the circle) is equal to the tangential speed we want at the center of the circle (ds/dt given by the y-axis input) times a large equation:

dθ/dt = ds/dt * sin^2(θ)/[a * (sin(θ) - θ) * (cos(θ) + 1)]

