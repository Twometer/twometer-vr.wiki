So, you want to build your own VR controllers? Let's go.

## Prerequisites
- A 3D printer (or 3D print ordering service)
- Your soldering skills
- Patience.

## Electronics
The trackers consist of electronics and a shell. The electronics are on a PCB, which you can either mill on a CNC (that's how I did it, so the PCB is single-sided) or order from a bord house such as JLC. The EDA files and the BOM can be found here: 

http://easyeda.com/Twometer/twometer-vr-controller

The main chip on the board is an ESP8266-12E microcontroller, to which you can flash the code in this repository using a programmer. You will also need an MPU6050 accelerometer/gyroscope chip. For better accuracy, you can also add a magnetometer chip that is compatible with the MPU6050.

You could probably do all this on a perfboard, but I don't think you _want_ to do that.

## The tracker ball
Twometer VR works by tracking red and blue glowing balls on top of the controllers. These can be found in the `hw/` folder and are called `sphere.stl`. Print those *in white* (or order a 3D print), and put red and blue LEDs inside respectively (not both in one, or you will get purple and it will not work). Then, print `sphere_adapter.stl` and glue it to the bottom of the sphere. This is the cylindrical part that you will later stick into the handle.

## The case
The case is in two halves to make assembly easier. Print both halves (`controller_handle_1.stl` and `controller_handle_2.stl`, you can print them in one go but Fusion 360 exported two STL files) and the bottom lid. Place all electronics and the battery inside the handle, put a charge controller, LED and switch inside the bottom lid, and wire according to the wiring diagram (TODO!).

*Hint:* Print the case with a raft or brim, or it will tip over at 95% printing progress and you have to start over. (#askMeHowIKnow)

> TODO: make a video or something about this, or nobody will understand