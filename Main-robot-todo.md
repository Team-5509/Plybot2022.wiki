Welcome to the Plybot2022 Todo!

***

* Planning electrical
  * Need to know control board sizes and locations. Talk with mechanical on this.
  * Need to know motors, sensors, and their locations. Talk with mechanical on this.
  * Need to know battery location on the robot. 
  * Need to know RSL location on the robot.
  * Create the base control boards. This requires cutting polycarb. Only drill holes for mounting to the robot at this time.
  * Create paper mock-ups of all electrical components. (The PDP, VRM Radio, Breaker, Rio, TalonSRX's, ETC.)
    * Use new power distribution hub from REV.
  * Lay out paper mock-ups. Keep motor controller near motor, breaker near battery, radio up-high, and breaker and RIO accessible. 
    * Double-check orientation of each component.
  * Can start drilling holes.
    * DO NOT DRILL THROUGH COMPONENTS.
      * Use pencil or punch to mark hole location.
  * Get components mounted. Cover ports with electrical tape.
  * Start making wires to connect everything.
    * [https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/how-to-wire-a-robot.html](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/how-to-wire-a-robot.html)
  * Have mentor go over wiring.
    * Double-check polarity.
    * Smoke test.
 * Firmware
  * Image the RIO. Connect using USB cable. Use the Robo RIO imaging tool.
    * MAKE SURE NO ONE TOUCHES THE CABLE!
  * Image the Talons.
    * Completely disconnect CAN bus. only connect a RIO, the Talon, and a single power hub. 
    * Use Phoenix tuner. Assign name and number. Each Talon must have a separate number. Keep track of each.
  * Image the Spark Maxes
    * Use the REV hardware client. https://docs.revrobotics.com/rev-control-system/managing-the-control-system/rev-hardware-client
    * Connect using USB-C cable. Give each Spark Max separate number. Numbers must be different than Talon's.
  * Image the power distribution hub.
    * Will follow same instructions as Spark's.
  * Image the radio. https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html#programming-your-radio
 * Programing
  * Create a new repository. Using Robot Builder, start a new project. Inside Robot Builder, setup your sub-systems and commands.