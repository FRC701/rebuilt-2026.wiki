What subsystems do we need?
TODO- Add link to CAD/image of finished bot

Use terminology that is common with design.

1. Chassis (ie Drive System)
2. Intake
3. Agitator
4. Feeder (move the fuel to the shooter)
5. Shooter (pre-shooter and shooter)
6. Climber
7. CANdle
8. Vision

## Chassis
### Swerve
* 1x Canivore for CANbus
* 1x Pigeon IMU/gyro for heading
* 4x MK4i modules (Each module has 2x Kraken 60 motors and 1x running on CANbus)

### Tuning
## Intake
* 2 Motors
* Requires Limit Switch
* Medium Difficulty
* Constants:10s

## Agitator
* 2 Total
* 1 Motor Each
* Constants:20s

## Feeder
* 1 Motor
* Easy Difficulty
* Constants:30s

## Shooter
* 2 Total
* 2 Motors Per
* Medium Difficulty
* Constants:40s

## Hood
* Hard Difficulty
* Constants:50s

## Climber
* 2 Motors
* Requires Limit Switch
* Medium Difficulty
* Constants:60s

## CANdle

See [CANdle Subsystem](CANdle-Subsystem)

## Vision
* 2x Limelight 4 cameras running PhotonVision for AprilTag tracking for field relative pose determination
(1x Limelight camera faces backwards and is aligned to the extended climber)
(1x Limelight Camera faces sideways and is rotated 90 degrees)
* 1x driver camera facing intake