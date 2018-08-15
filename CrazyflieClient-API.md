# Introduction
The CrazyflieClient API is a simple and expressive tool for programming autonomous flight behaviors for Bitcraze Crazyflie 2.0. With this API, you can command the Crazyflie to move in three dimensions using velocity requests or position requests. You can also change the vehicle parameters, and download any subset of the vehicle telemetry (such as sensor data or estimator and controller state) over the CrazyRadio. The CrazyflieClient API is designed to closely mirror the official [Bitcraze python API](https://github.com/bitcraze/crazyflie-lib-python). Hence, this API should be familiar to Bitcraze users, while still providing ROS integration.

Here we will cover the following points 
- The relationship between the client API and the server node
- The position control functions of the client API
- The velocity control functions of the client API
- Getting / Setting vehicle parameters
- Configuring and downloading telemetry logs

# Relationship with the Server

# The CrazyflieClient object
The CrazyflieClient object implements the bulk of the client API. An instance of this class provides an interface to a single crazyflie on the server. Hence, if your program involves multiple crazyflies, you will need an instance of this class for each of them.

The constructor of this class takes a single argument: the namespace of the crazyflie. Typically this is `/<crazyflie name>`, where the crazyflie name is specified in the `config.yaml` file.

# Position Control Functions
There are many functions of the CrazyflieClient object that implement natural and intuitive movements. More specifically, these functions command the crazyflie to move to a position relative to its current pose. They are documented here

- take_off(height, velocity=VELOCITY)
  - height:   height to take off to in meters
  - velocity: speed of the maneuver in meters per second

- land(velocity=VELOCITY)

- left(self, distance_m, velocity=VELOCITY)
  - distance_m: distance to travel in meters

- right(self, distance_m, velocity=VELOCITY)

- forward(self, distance_m, velociy=VELOCITY)

- back(self, distance_m, velocity=VELOCITY)

- up(self, distance_m, velocity=VELOCITY)

- down(self, distance_m, velocity=VELOCITY)

- turn_left(self, angle_degrees, rate=RATE)
  - angle_degrees:  angle to yaw in degrees
  - rate:           turn rate in degrees per second

- turn_right(self, angle_degrees, rate=RATE)

- circle_left(self, radius_m, velocity=VELOCITY, angle_degrees=360.)
  - causes the vehicle to fly in a circular arc
  - radius_m:      radius of curvature of the arc in meters
  - velocity:      speed of the maneuver in meters per second
  - angle_degrees: angle to turn through

- circle_right(self, radius_m, velocity=VELOCITY, angle_degrees=360.)

- move_distance(self, distance_x_m, distance_y_m, distance_z_m, velocity=VELOCITY)
  - displace by a 3D vector
# Velocity Control Functions


# Parameters and Logging Functions
