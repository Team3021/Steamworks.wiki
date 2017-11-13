# Core Robot Class
* Sample Robot: A basic robot; does not loop on its own
* Iterative Robot: Periodic() methods are called every 20ms during appropriate game mode (Autonomous, TeleOperated)

We also created a command system in the 2017 robot which allows us to run small sets of instructions (e.g. turn 90 degrees left).

# Command-Based Robot
* Not a base class like Sample Robot and Iterative Robot, but available as an option for creating a new project
* Easy way to create larger programs
* Useful for writing autonomous sequences

# Controllers
A controller is any object in the code that can direct the robot's motion. In addition to joysticks and button panels, this includes sensors like gyroscopes.
Stanley supports these controllers:
* Joystick (WPI class)
    * Joystick (physical)
    * Button Panel (called Xin-Mo Controller on drive station)
    * XBOX 360 controller
* NAVX (gyroscope, third-party)
* Vision controller (unused, would have been used to target reflective tape with camera)