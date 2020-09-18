This page is dedicated to a description of the agitator controller and how it has been integrated into
the command/subsystem framework. The agitator subsystem subsystem and its associated commands
are designed to be highly configurable and are used for standard robot agitator control. The
configurability of the agitator subsystem allowed its commands to be also used for engineer
mechanism control as well as feeder control on both the hero and the sentinel. See the source code
[here](https://github.com/uw-advanced-robotics/aruw-mcb/tree/develop/aruw-mcb-project/src/aruwsrc/control/agitator).
This page assumes you have read the page on the [[Command Subsystem Framework]] before looking at
this page.

## Agitator Subsystem

The agitator subsystem defines a highly configurable position motor controller and its associated
hardware whose position is unwrapped. The agitator subsystem is solely responsible for the control
of a `DjiMotor` with a specified CAN ID and CAN bus. The agitator subsystem defines the following
API to be used by agitator commands:

- `setAgitatorDesiredAngle`, `getAgitatorAngle`, `getAgitatorDesiredAngle`: These functions are used
  for interacting with the position PID controller that regulates the position of the agitator
  motor. The function `getAgitatorAngle` returns an unwrapped angle. This is the same angle used in
  the position PID controller, where it is compared to the desired angle to calculate PID error.
- `agitatorCalibrateHere`, `isAgitatorCalibrated`: These functions are used for calibrating the
  position of the agitator motor. When `agitatorCalibrateHere` is called, if the agitator motor is
  online, the position of the motor will be reset such that zero radians is the current position of
  the motor.
- `armAgitatorUnjamTimer`, `disarmAgitatorUnjamTimer` `isAgitatorJammed`: We use a timer to
  determine if an agitator rotation has failed (presumably due to a mechanical jam). The subsystem is responsible for storing this timer
  and providing an API for commands to interact with it. This allows other subsystems and commands
  to see whether or not the agitator has been jammed.

In addition to the above, the agitator subsystem's `refresh` function either acts to initialize the
motor if it is uninitialized or otherwise runs the agitator position PID controller.

The above description only touches on some of the agitator subsystem's features. For full API docs,
refer
[here](https://aruw.gitlab.io/controls/aruw-mcb/api/classaruwsrc_1_1agitator_1_1AgitatorSubsystem.html).

<img src="uploads/agitator_subsystem_refresh.png" width=1000px>

## Agitator Rotate Command

The rotate command provides a convenient way to rotate the agitator subsystem some desired angle at
some desired speed and with some desired minimum rotation time. This command also arms and disarms
the agitator jam timer. Thanks to the high level API provided by the agitator subsystem, the rotate
command becomes very simple.

Similar to the agitator subsystem, see
[here](https://aruw.gitlab.io/controls/aruw-mcb/api/classaruwsrc_1_1agitator_1_1AgitatorRotateCommand.html)
for complete documentation.

Below is a block diagram of the agitator rotate command's `initialize`, `execute`, and `end`
functions.

<img src="uploads/agitator_rotate_command.png" width=1000px>

## Agitator Unjam Command

As part of the mechanical team's development of the feeder system, prototype agitators were tested
for jams both with and without the unjam command. These tests proved that the unjam command is very
effective at resolving most jam conditions.

The general formula for unjamming is as follows:
1. Choose a random angle to rotate backwards.
2. Rotate back until either the agitator has reached the desired angle or a rotate timeout has
   expired.
3. Attempt to rotate forward.
4. If a rotate timeout has expired and the agitator has not reached the original position, repeat
   steps 1-3.
5. If in states 1-4 for some extended period of time, rotate the agitator backwards a large amount,
   then end the command.

The agitator command houses a simple state machine with the following states to operate the formula
described above:

- `AGITATOR_SALVATION_UNJAM_BACK`: In this state, the connected agitator is rotated back a single
  revolution. This state is only entered if the agitator has been unjamming for some time
  unsuccessfully.
- `AGITATOR_UNJAM_BACK`: In this state the agitator is rotated back some random angle.
- `AGITATOR_UNJAM_RESET`: This state is responsible for rotating the agitator back to the position
  that the agitator started at when the unjam command was started.
- `FINISHED`: A no-op state. When in this state, the command is considered to be finished.

Below is a block diagram of the agitator unjam command's `initialize`, `execute`, and `end`
functions. 

<img src="uploads/agitator_unjam_command.png" width=1000px>

## Agitator Shoot Comprised Command

The agitator shoot comprised command houses a rotate and unjam command. Here is where a comprised
command is very useful. One can easily run tests and optimize the rotate and unjam commands
individually and then combine them inside the comprised command. The shoot comprised command
initially schedules the rotate command. Then in its `execute` function, it checks to see if the
agitator is jammed and if so, an unjam command is scheduled to replace the rotate command.

Below is a block diagram of the shoot comprised command. Note here that
`AgitatorShootComprisedCommand`'s `comprisedCommandScheduler::run` refers to the `run` function of
the command scheduler instance in that the comprised command owns. See [[Command Subsystem
Framework]] if you have not already and are confused about how a comprised command operates.

<img src="uploads/agitator_shoot_comprised_command_execute.png" width=1000px>
