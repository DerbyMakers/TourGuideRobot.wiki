The robot needs some form of proximity sensor to avoid driving into obstructions. It has been proposed that there be more than one system.

It may be useful to have directional sensing for cases such as:
* not stopping if something is close behind the robot
* not turning into something close  beside the robot

# Physical switches
The last line of defence will be bars or skirts operating physical switches to trigger motor stop on contact.
# Non-contact sensors
## Infrared reflective sensors
Similar to those in hands-free taps and hand driers. Detection of a modulated signal is needed to avoid being triggered by sunlight. Variability of detection range due to differing reflectivity of the obstruction could be an issue - black clothes may not be detected until very close, while retroreflective materials like those on hi-vis vests may trigger a stop from a great distance.
## Ultrasonic rangefinding
How directional is this?
## Capacitive sensing
The [Arduino CapaciticeSensor library](http://playground.arduino.cc/Main/CapacitiveSensor) allows for easy creation of capacitive sensors, using something like a wire or an area of foil as a sensor electrode. It uses n+1 pins for n sensor channels, and n high value resistors. A 'ground' electrode will be needed if there isn't a ground connection, and maybe n low value capacitors to increase stability. If resistors ~50MR are used the sensing range can be over 0.5m. The sensor library returns a number that increases with proximity. The example code is very simple and easy to test. 