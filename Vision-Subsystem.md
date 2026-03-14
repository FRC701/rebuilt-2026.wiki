
## Limelight Standard Operating Procedure (work in progress)

Here is a standard operating procedure for getting a Limelight using photonvision working for the RoboVikes team.

### Background

The Limelight uses its configuration to identify which objects in its image is most likely to be the target. It then sends this information to the RoboRIO where the main code is running.The Limelight is a raspberry pi compute module with a camera

For information about how to install the Limelight software and access the dashboard, visit the [official Limelight documentation](https://docs.Limelightvision.io/en/latest/)


### Necessary Equipment

- Computer with Windows
- USB type C to USB port
- Robovikes has Limelight v3A and v4 (https://limelightvision.io/collections/products)
- PhotonVision calibration sheet, calipers/measuring tape, with clipboard, and tape

### Install software

- Download and install Limelight usb drivers (https://limelightvision.io/pages/downloads)
- Download and install RaspberryPi Imager (https://github.com/raspberrypi/rpi-imager/releases) (v2.0.0 only)
- Download the latest PhotonVision firmware image release [here](https://github.com/PhotonVision/photonvision/releases)
- Connect usb cable to Limelight and plug into computer. If it doesn't show up, make sure you have installed the Limelight USB drivers correctly
- Open RaspberryPi imager
- Flash PhotonVision firmware
- Install firmware on Limelight 
- [Install photonVision library]
(https://docs.photonvision.org/en/latest/docs/programming/photonlib/adding-vendordep.html)

## Wiring
- Wire it up following these instructions: https://docs.limelightvision.io/docs/docs-limelight/getting-started/limelight-4#2-wiring-limelight-4
- Connect the Limelight to a network (through radio, router or switch) that is shared by the laptop.
<img width="580" height="371" alt="image" src="https://github.com/user-attachments/assets/f8bd27b8-16e0-4533-9827-763eb713fb4b" />

## Setup
- Power on limelight
- Connect to RoboRio
- In browser connect to photon vision at the address `photonvision0.local:5800` for forward camera
- In browser connect to photon vision at the address `photonvision1.local:5800` for reverse camera
- In browser connect to photon vision at the address `photonvision2.local:5800` for right camera

- Set Team Number to `701`
- On Dashboard
    - Under Cameras, turn off Driver Mode
    - Click APRILTAG
        - Select AprilTag 36h11 (6.5in)
    - In the camera pipeline window, use the interface to update the camera name and pipeline.
        - Note: the camera name must match the
        - Rename photonvision (Default) to photonvision0,photonvision1, photonvision2 - each camera name must be unique
        - Rename Pipeline to AprilTag2026
        - Select Type AprilTag

 
## Print a case


## Calibration


- Print the PhotonVision chessboard 8x8x1 calibration sheet (`calibrationTarget-Chessboard.pdf`)
- Measure the square with calipers - should be close to 1". Write actual value (e.g. 0.97") in.
- Tape the sheet to a clipboard or piece of wood with a large border.
- You must calibrate at least one resolution to get 3d pose estimates 
- Go to Cameras tab
- For best distance and pose estimation results, calibrate at a resolution of at least 640 x 480.
- Follow calibration instructions.
- Start calibration.                              
- Move board around until colored lines appear and collect an image. Repeat at least 12 times. More is better. 
- Save calibration.
- Repeat calibration for other resolutions. The higher the resolution, the lower frame rate.



- If you have a [calib.io](https://calib.io/) ChArUco Target you will have to enter the paramaters of your target. For example if your target says “9x12 | Checker Size: 30 mm | Marker Size: 22 mm | Dictionary: ArUco DICT 5x5”, you would have to set the board type to Dict_5x5_1000, the pattern spacing to 1.1811 in (30 mm converted to inches), the marker size 0.866142 in (22 mm converted to inches), the board width to 12 and the board height to 9. If you chose the wrong tag family the board wont be detected during calibration. If you swap the width and height your calibration will have a very high error.



## Port Forwarding

- In the `Robot.java` code, add the following line to the robotInit() function.

`Add PortForwarder.add(5800, "photonvision.local", 5800);`

## Camera Streams (For dashboard?):

-Cameras will stream on ports `1181` and `1182` for the first camera and `1183` and `1184` for the second camera.
- Once connected and ready to connect to the RoboRIO, set a static IP to `10.7.1.11` for the first Limelight and `10.7.1.12` for the second Limelight.

## Observing results
- Update `VisionSubsystem.java` with any Limelight related variables you want to observe
- Connect Limelight to RoboRio
- Connect to RoboRio using driver station
- Open ShuffleBoard
- Point robot to AprilTags and watch the ShuffleBoard update
- Verify a good calibration by checking the calculated distance and the yaw with a tape measure and compass
