## Limelight 4 + PhotonVision Standard Operating Procedure (2026 Season)

### Background

The Limelight 4 is a smart camera coprocessor that can run PhotonVision firmware. PhotonVision processes camera images on the device and sends target data to the RoboRIO over NetworkTables. The RoboRIO runs the main robot code and reads that data.

For general PhotonVision documentation, visit [docs.photonvision.org](https://docs.photonvision.org/en/latest/).

---

### Necessary Equipment

- Computer with USB-A port (or USB-C dongle if no USB-A port)
- USB-A to USB-C cable
- Limelight 4
- Small Allen key or screwdriver to press the reset button on the front of the Limelight
- Limelight Hardware Manager installed (available at [limelightvision.io/pages/downloads](https://limelightvision.io/pages/downloads))
- Raspberry Pi Imager v2.0.0 installed (do not use v2.0.2 or later - those versions fail to write the image)
- PhotonVision image downloaded from the [GitHub releases page](https://github.com/PhotonVision/photonvision/releases) - current release as of March 2026: `photonvision-v2026.3.1-linuxarm64_limelight4.img.xz`
- Calipers, clipboard, and tape

---
### Wiring

- Wire it up following these instructions: https://docs.limelightvision.io/docs/docs-limelight/getting-started/limelight-4#2-wiring-limelight-4
- Connect the Limelight to a network (through radio, router or switch) that is shared by the laptop.
<img width="580" height="371" alt="image" src="https://github.com/user-attachments/assets/f8bd27b8-16e0-4533-9827-763eb713fb4b" />


### Flash the OS

#### Put the Limelight into Flash Mode

1. Press and hold the reset button on the front of the Limelight.
2. While holding the button, plug the USB-C cable into the Limelight and into your computer. The Limelight will power on automatically.
3. Release the button. The LEDs will not blink - this means the Limelight is in flash mode.

#### Detect the Device using Limelight Hardware Manager

1. Open Limelight Hardware Manager.
2. Click "Flash OS."
3. Click "Select Device" a couple of times.
4. Wait for the terminal to show that the device has been detected. You are looking for output like:
```
[LLDriveManager] LL/RPI DEVICE DETECTED: 'mmcblk0 USB Device'
[LLDriveManager] Found 1 eligible drives.
```

5. Dismiss any popup windows that appear.

#### Flash the Image using Raspberry Pi Imager

1. Open Raspberry Pi Imager.
2. Under Device, select "Raspberry Pi 5."
3. Under OS, select "Use custom," then select your downloaded `photonvision-v...-linuxarm64_limelight4.img.xz` file.
4. Under Storage, select the `mmcblk0 USB Device` that is approximately 14.6 GB.
5. Click "Next," then "Write."
6. Dismiss any popup windows that appear.

#### Power and Network

- Power the Limelight via +12V directly from your PDP, PDH, or Mini PDP using 18-20AWG wire and a 5A or 10A breaker. Note: PoE is not supported on the Limelight 4.
- Connect an ethernet cable from the Limelight to your robot radio.
- Power up the board or robot.
- Connect your laptop to the radio wirelessly or through the DS port.

---

### Configuration

1. Open a browser and go to `photonvision.local:5800`.
2. Go to the Camera Matching tab and activate the camera.
3. Go to the Settings tab:
   - Set Team Number to `701`
   - Set Hostname to `photonvision0`, `photonvision1`, or `photonvision2` for the forward, reverse, or right camera respectively
4. Go to the Dashboard tab and set the camera name to match the camera direction:
   - Forward camera: `forwardPhotonvisionCamera`
   - Reverse camera: `reversePhotonvisionCamera`
   - Right camera: `rightPhotonvisionCamera`

   The camera name in the UI must exactly match the name used in your `PhotonCamera` constructor in robot code.

5. In the Cameras tab, create a pipeline, name it `AprilTag2026`, and set the type to AprilTag with family `36h11`.
6. Turn off NetworkTables Server in Settings (the RoboRIO is the NT server - this must be off when working on a robot).

Field layout note: PhotonVision ships by default with the 2026 welded field layout JSON. For the 2026 Rebuilt Season there are two layouts - welded and Andymark. Verify which layout matches your practice field in the Settings tab under "AprilTag Field Layout" and upload the correct one if needed.

---

### Calibration

Calibration is required for 3D pose estimation. You must calibrate at least one resolution.

#### Generate and Print the Calibration Board

1. In the PhotonVision dashboard, go to the Camera tab and click "Generate Board."
2. Allow the download when prompted (click "Keep" if the browser warns you).
3. Open the downloaded file `calibrationTarget-Charuco.pdf` and print it at exactly 100% scale with no fit-to-page or scaling applied.

#### Prepare the Board

- After printing, measure the actual marker size (the ArUco marker inside each square) and the pattern spacing (the full black square size) with calipers. Do not rely on the nominal values - printers are not perfectly accurate.
- Tape the board flat to a clipboard or piece of wood with a large border around it. The board must remain flat during calibration.

#### Run Calibration

1. In the Camera tab, select the resolution you want to calibrate. Calibrate at 640x480 or higher for useful pose estimation results. Higher resolution improves accuracy but reduces frame rate.
2. Enter the board parameters:
   - Board type: `Dict_4x4_1000`
   - Marker size: your measured ArUco marker size in inches
   - Pattern spacing: your measured black square size in inches
   - Do not select the old OpenCV pattern option.
3. Click "Start Calibration."
4. Move the board to various angles and positions in front of the camera. When the overlay lines appear aligned with the board, capture a snapshot. Collect at least 12 images covering the full camera field of view - more is better.
5. Check that the overlay matches the actual board in each captured image. The closer the overdrawn points are to the true corners, the more accurate the final calibration will be.
6. Click "Finish Calibration" and wait for the process to complete.
7. Verify the results: the mean error should be less than 1 pixel, and the reported FOV should be within roughly 10 degrees of the camera's specified FOV.
8. Repeat calibration for any additional resolutions you intend to use.

---

### Port Forwarding

> If your robot uses the VH-109 radio (2025 season and later), do not use port forwarding. Instead, tether your laptop to the dedicated DS ethernet port on the VH-109.

To access the vision dashboard while tethered to the RoboRIO over USB on an older radio setup, add port forwarding in `Robot.java`. Each device needs a different local port, all forwarding to port 5800 on their respective hostname:
```java
@Override
public void robotInit() {
    PortForwarder.add(5800, "photonvision0.local", 5800);
    PortForwarder.add(5801, "photonvision1.local", 5800);
    PortForwarder.add(5802, "photonvision2.local", 5800);
}
```

You can then reach each dashboard at `localhost:5800`, `localhost:5801`, and `localhost:5802` respectively while tethered.

Camera streams start at port 1181, with two ports per camera (1181 and 1182 for camera one, 1183 and 1184 for camera two, etc.). To find the port for a specific camera, double-click its stream in the UI - it will open in a separate page with the port listed below the stream.

---

### Observing Results

- Update `VisionSubsystem.java` with camera names matching what you set in the PhotonVision UI, along with any variables you want to observe.
- Connect the Limelights to the RoboRIO via the robot network.
- Connect to the RoboRIO using the Driver Station.
- Open Shuffleboard.
- Point the robot at AprilTags and watch Shuffleboard update.
- Verify calibration accuracy by comparing the calculated distance and yaw against a tape measure and compass.
- Confirm the NetworkTables Server is off in PhotonVision settings when working on the robot.

