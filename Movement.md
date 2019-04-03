Manages movement for motor and gripper control.
## Inputs - move_it:
### Distance
* float32 in cm
### Angle
* int16 in degrees
### Open/close
* uint8
  * 0: do nothing
  * 1: close
  * 2: open
## Outputs - grabber:
### Angle
* uint8 in degrees
   * 125: close
   * 60: open
## Outputs - cmd_vel:
### linear
### angular