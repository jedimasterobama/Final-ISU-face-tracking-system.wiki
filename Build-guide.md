### Materials:
* Raspberry Pi 4 with a 64-bit os
* DC power supply (should be able to deliver a constant 5-6v)
* 2 Servo Motors
* Pi camera
* Raspberry Pi 4 case
* Tiny fan
* small breadboard
* 3d printer

### Schematic:
(The camera is attached using a different method)


![circuit](https://github.com/jedimasterobama/Final-ISU-face-tracking-system/assets/147659476/dbc5b049-6249-40de-a5fd-f8c6e8e130c2)

Building process
Now that you understand how everything works we can start building
First, find a piece of wood and cut it into a square shape
now you want to connect the control horn of your pan servo to the base
it should look a little like this: 

Now we will start assembling the main body of the face tracker
Connect the pan servo motor to the base of the Raspberry Pi case
Now connect the tilt servo motor to the top of the case but make sure to not block the camera port
This is what it should look like:



Now you have to connect the camera here's a [tutorial](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera) for that
Just look at how they connected it the rest doesn't apply to us

Now let's see if the camera is working
go to the terminal on your Raspberry Pi and type the following:

``` $ libcamera-hello ```

If you see something like this your camera is working:


now we can connect it to the tilt servo motor arm to the camera and your final product should look similar to this:

Since everything is now in place we can start downloading everything for this to work