``Windspeed WiKi!``

# Introduction
It is a small working model for integrated anemometer and windvane. 
It has utilized microcontroller (atmega8) to do data collection from mechanical fixtures designed to measure speed and direction. Controller does necessary calculations to display readings

#Components
There are four parts of this model
+ Control board (inside blue box) with rocket type structure
+ 9 Sensor boards to detect position of circular card driven by movement
+ Direction sensing mechanical structure
+ Speed sensing mechanical structure

## Control Board or Controller
Controller has got interface to 
+ sensor boards to get data, 
+ LCD to send calculated values for user interpretation, 
+ stores calibration data required to provide accurate readings

## Sensors
8 out of 9 sensor boards detect 8 possible directions of wind-vane. They should be equally spaced on a circle concentric with axis of wind vane.  1 sensor board Is on the speed sensing apparatus. LEDs on these boards glow when the transmitted Infra-red light is not received. When circular cut-out part comes on top, IR does not get reflected. This is detected as the discrete position of vane.

##Wind Direction
WindVane structure (direction sensing) is divided into two parts 
a.	Fixture attached to base provide container pipe (container)
b.	Aerodynamic structure with attached circular plate to align with wind direction (called vane)
Vane is inserted into vane to freely move and position circular plate with 45degree angle cut on top of one of the 8 sensor boards. Axis should be 90degrees to base.

## Speed Sensing
Speed Sensing structure has again two parts:
a.	the same container as in WindVane. 
b.	circular plate is inserted with axis to move freely inside container, with fins bent in one direction
This structure converts linear wind motion into circular motion. Speed is measured in rotations / second. This can be converted into km / hr by appropriate calibration.

# Calibration
This integrated apparatus in it’s current state provides fair idea on concepts which can be further evolved by:

+ Implementing calibrating functionality for direction granularity and speed in Km/hr
+ Stabilizing mechanical structure using heavy base and metallic moving structure with lubrication/bearings

Calibration is a process of removing error by fine tuning variables used in conversion process.

# Sensor circuits
This board has got three components which would be part of calibration to

+ Adjust the sensitivity as per distance of circular plate from sensor
+ Place appropriately to capture direction accurately

Three components are:

+ Amplifier – pick up signal detected because of reflection of IR light
+ Sensors and transmitter of IR
+ Varistor to adjust increasing strength of signal

# Some physics

## Vane dynamics
Here concept of path of least resistance for wind is applied. Structure requires fine tuning to minimize unnecessary movements. Thin part will always face opposite to wind direction. Thick part will move away and get aligned towards wind direction.

## Anemometer dynamics
 