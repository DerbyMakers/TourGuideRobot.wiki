This is a list of future projects, sorted approximately into beginner, intermediate, and more advanced levels.  The key point is there is something for everyone here.  You don't need existing skills to tackle things on this list - if you'd like to do one of them, get in touch with someone on a Wednesday or Thursday at the SilkMill - there are lots of people around who can help point you in the right direction, and guide you through.  

##Beginner:
* Tidy up the low-voltage wiring (between arduinos and motor control board) so that it runs around the edge of the box.  There are some 3d printed clips inside the box to do this with.  You’ll need some longer wires, a screwdriver and some short screws from the workshop. 

* Wire a switch into the low-current wiring for the electronics.  In combination with the item below, this will allow the robot to be switched off without disconnecting battery terminals. 

* Wire in a DC circuit-breaker of the appropriate amperage into the main high-current wiring.  This will act as an on/off switch, and also safeguard the motor controller. 

* Wire in an automotive kill-switch on the exterior of the box.  This will allow disconnection of all electrics, and a nice visual flag that everything is disconnected.  Important for the museum to be able to do this, and check it very quickly (without opening the box, etc). 

* Grease the battery terminals to prevent corrosion.  Any grease will do.  Just make sure they’re nice and clean of corrosion before greasing them. 

* Find an electronic chip that will play an attractive tune whenever the robot is moving (similar to electric cars in Japan).  This is a safety feature which allows people to stay aware of the robot’s location without keeping it in sight.  Reduces the possibility of the robot moving up behind someone and causing a trip when they step backwards, unaware that it was there. 

* Add physical bumper switches all the way around the robot.  These switches can be wired into the safety Arduino, so that if the robot ever bumps into anything, all motors will stop.  One way to do this is to add a switch at each end of a bumper bar, on each side of the robot (8 switches total).  If you do it this way, make sure that you find a way for collisions on the corners to be reliably detected, and that the bumper bars do not interfere with each other.  Bonus points for incorporating SID’s buffers into the design. 

* Mount the speech box into the robot, including mounting the barcode scanner to read and speak barcodes on the ground.

* Find a way for SID to exhibit an object, while also having a Perspex lid which allows the inside of the box to be seen.  The original intent was for SID to carry exhibits to visitors.  It would be great if this was possible while also seeing the inner workings of the box.  If you have time a fancy futuristic orrery to exhibit would be great!  A link to the other Derby Museums sites, and to Joseph Wright’s painting. 


##Intermediate:

* Write a startup procedure for the robot, and upload to the GitHub project wiki.  The GitHub project wiki is here: https://github.com/DerbyMakers/TourGuideRobot/wiki

* Wire in a high-current relay to separate motor currents from e-stop switches.  E-stops should run on low-current 5V or 12V, and the relay should close the high-current wiring.  Is it possible to use solid-state DC relay to reduce power consumption?  Is this a priority anyway?  What’s the power consumption of a standard electromagnetic relay/contacter. 

* Add an LED array to the lower front of the box, to mirror where the IR line-sensors believe the white line is.  This is a fun project, and allows visitors to easily understand what the robot is doing, and how it’s detecting and following the white line. 

* Add ultrasonic sensors to the safety circuit.  Ensure full coverage to the front, the front corners, and the front sides of the robot.  The front sensors should be able to stop for a broomstick, at a distance of 50cm.  The side sensors could tolerate closer objects, but should reliably stop the robot from running into things.  It might be that the IR sensors could be removed completely.  When an object is detected, the robot should stop immediately.  When the obstacle is removed, ideally the robot will start up again smoothly (soft-start), after a delay of 200ms or so.  Add “stop” lights if necessary, so that the reason for the robot stopping is always clear. 

* Find a way to allow drive-by charging at a docking station.  OR, find a way to easily swap standard car battery “modules” so that museum staff can do battery changes. 

* Give SID the 2nd of 5 senses.  SID can already see.  “Ears” will allow SID to listen to sounds and play them back.  Think of something that this might be useful for.  Perhaps recording montages of sound and images, and playing them back to visitors as a sort of ongoing art exhibit.  I don’t know, clutching at straws here!  You’ll think of something…!

* Write some documentation on the GitHub project wiki.  Good documentation helps others get involved in the project, and will help get us to where we’re going faster…  The GitHub project wiki is here: https://github.com/DerbyMakers/TourGuideRobot/wiki

* Add an LCD screen through which we can easily edit motor control PID settings without re-uploading the program from the Arduino IDE.  Could also be used to read motor speeds (if there is enough serial speed to do this without degrading the performance of the robot).


##Advanced:

* Incorporate a Kivy touchscreen running on raspberry Pi.  Include various menu items including stop, go, manual control, “selfie mode”, tweet a picture, “take me to the jet engine”, “tell me a joke”, etc…

* Incorporate an auto-calibrate routine into the Arduino startup procedure.  When the robot is started up on the line, slowly rotate left and right to scan the IR sensors over the line.  When the sensors are calibrated, start moving automatically.  You will need to add wires to the motor controller to allow motors to rotate backwards; currently these are hard-wired to rotate forwards only.  You will probably need to modify code on both the IR line Arduino, and the motor control Arduino. 

* Find a way to auto-update the speech box from files hosted on github, so that museum staff can alter what text is spoken at each point in the tour. 

* Find a way to reliably handle splitting and re-joining of different routes on the white-line track.  This will allow different tour routes in the future. 

* Investigate replacing the IR line-sensing with an OpenCV alternative, using a webcam and Raspberry Pi.  This should be more tolerant of different floor colours, textures, and reflectivities.  For example, an OpenCV alternative should enable to robot to move reliably from a black floor, across a metal plate, onto a tiled floor (eg the floor under the RB211 engine), or from green to pink floor in the workshop.  It should also be able to ignore irrelevant detail on the floor (for example litter).  Perhaps it would also be able to replace the barcode scanner, by replacing barcodes with vinyl numbers on the floor which are readable by humans as part of a normal exhibition. 

* Investigate the possibility to use SID as a platform for “mapping” the SilkMill.  Like a 2D version of google streetview, where SID can create a 2D floorplan of the museum, updating it as he goes along.  As exhibits are moved, SID will update his internal map of objects.  This would allow SID to be able to tell the difference between a display object (stays in the same place over repeat drive-bys), and a visitor (different places every time), while not colliding with either.  Could be integrated with voicebox to greet visitors, etc. 

* Find a way for SID to connect to the internet through the silkmill’s wifi.  This has an “I accept the terms and conditions” button that I am not sure how to overcome on a raspberry pi without a screen and a web browser.  Doing this would allow various things to happen, including using the google voice API as an alternative to espeak (clearer voice greetings), as well as updating raspberry pi code automatically through github (updating spoken phrases remotely). 