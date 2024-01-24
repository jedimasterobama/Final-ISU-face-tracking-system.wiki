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

![IMG_7181](https://github.com/jedimasterobama/Final-ISU-face-tracking-system/assets/147659476/9a5ef35d-2f7f-4d26-a02a-1d4e24a12981)

Now we will start assembling the main body of the face tracker
Connect the pan servo motor to the base of the Raspberry Pi case
Now connect the tilt servo motor to the top of the case but make sure not to block the camera port
This is what it should look like:

![IMG_7182](https://github.com/jedimasterobama/Final-ISU-face-tracking-system/assets/147659476/90b5b467-09a4-4350-98c3-cb850bb2e6fe)

Now you have to connect the camera. Here's a [tutorial](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera) for that.
Just look at how they connected it the rest doesn't apply to us

Now let's see if the camera is working
go to the terminal on your Raspberry Pi and type the following:

``` $ libcamera-hello ```

If you see something like this and a new window pops up with your camera recording for a few seconds, your camera is working:

![image](https://github.com/jedimasterobama/Final-ISU-face-tracking-system/assets/147659476/5d1ea56c-50d1-4385-8cb6-684982c36c64)

now we can connect it to the tilt servo motor arm to the camera and your final product should look similar to this:

![IMG_7180](https://github.com/jedimasterobama/Final-ISU-face-tracking-system/assets/147659476/b8904194-f825-433f-bc34-d81944c7dee7)

(For the wiring just follow the schematic and for where to connect the GPIO pins just connect the pan signal wire to GPIO 4 and the tilt signal wire to GPIO 7)

Since everything is now in place we can start downloading everything for this to work

First, update your Pi to make sure you have all the packages:
``` $ sudo apt-get update ```

Now we install all the necessary libraries for the code:

``` $ pip install opencv-python==4.5.3.56 ```

``` $ pip install picamera2 ```

``` $ pip install RPi.GPIO2 ```

For the final step use the thorny code editor to open and run the code and make sure everything is connected properly and your code should run fine. 