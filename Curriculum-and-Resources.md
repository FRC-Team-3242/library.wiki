This page is intended to lay out a curriculum that the programming team should follow in order to gain the knowledge and skills to be a productive member of the team.  This page won't tell you how to set things up (see "Setting up your computer"). The "Robotics Practice" sections should be practiced on real robots (usually from previous years) during the preseason.

Universal FRC Resources:

[Google](google.com) - Don't be afraid to just google stuff. If you can find the answer to your problem, then you've succeeded. Provided that you aren't just blindly copying code without knowing how it works.

[WPIlibs FRC Control System](https://wpilib.screenstepslive.com/s/4485) -  contains a lot of important info that you will need and, since is maintained by FIRST, its info is almost always accurate and up to date. The "Java Programming" section is particularly relevant to us, but really the entire thing is worth reading. The only real problems with it are that it often uses highly technical (read: confusing) language and that the pages can be somewhat disjointedly organized. It therefore can be confusing for beginners to use on their own. This guide will often refer to specific sections as resources and it is recommended for all team members to eventually read. **This resource is structured as a guide.** This means that it contains step-by-step instructions that are highly useful for beginners.

[FRC Programming Done Right](https://frc-pdr.readthedocs.io/en/latest/) - Community made guide to FRC Programming. Has some gaps and sparse explanations, but has a lot of info that's hard to find elsewhere, such as the details of vision processing as used in FRC and PID tuning techniques. While it is structured as a guide, most of the info might be difficult to understand for beginners and it doesn't really cover basic topics very much.

[Chief Delphi (Forum)](https://www.chiefdelphi.com/forums/portal.php) -  The main community forum for FRC. Contains lots of good info, and can be a good way to ask for help (if you can't ask a team member, figure it out, or find an already made guide. But since it's a forum, the info is largely unstructured; usually it's easier to just Google the issue (sometimes the results will include a Chief Delphi link).

[FRC javadocs](http://first.wpi.edu/FRC/roborio/release/docs/java/) - documentation for included FRC library. Good detail, but like any documentation, you kinda have to know what you're looking for in order to use it.

Old Projects on Github - Completed projects on github can be used as a reference. The 2016 project is a complete robot, featuring driving, subsystems (shooting, ect.), sensors, and autonomous (but no vision). The 2017 Pre-season project has only drive code and can serve as simplified example.


------------------------------------------------------------------------------------------------------------


# 1. Java/Programming Basics   

Gotta learn how to program before you can learn how to program robots.

Main Topics: variables (doubles, ints, strings), arrays, using functions/methods, using objects (making them (constructors),  using object methods), loops (for, while, do-while), conditionals (if and switch statements), object-oriented programming (making your own classes, object methods, constructors, instance variables). Know how to make and edit programs in eclipse.

Resources:

[University of Helsinki Java Course](http://mooc.fi/courses/2013/programming-part-1/) - Comprehensive course to teach the basics of Java and Object-Oriented Programming. Part 1 should be completed by _all_ members (unless you are taking AP Computer Science or can provide a **highly** compelling argument that you shouldn't have to).

[Official Java Tutorials (Learning the Java Language)](https://docs.oracle.com/javase/tutorial/java/index.html) - Official and comprehensive, but can be quite technical. May have more than you _need_ to know, but you can never know too much. Especially check out "Language Basics" and "Classes and Objects". Good for finding info on specific Java tools.

# 2. Git + Github

Git is an essential tool that is used for collaboration, version control, and cloud backup/storage (through GitHub). Unfortunately, it's a tool that you gotta learn how to use. Can be practiced with simple text files.

Main Topics: Adding, history (log command), (checking the) status, committing, branching, pushing, pulling, merging, merge conflicts, collaboration, reverting, rebasing, checkout

Resources:

[Official Git Tutorial](https://git-scm.com/docs/gittutorial) - "This tutorial explains how to import a new project into Git, make changes to it, and share changes with other developers." Official git tutorial, so an extremely reliable source of info. Simple - but in a good way. Good for beginners and for reference for the more experienced.

[Try Git](https://try.github.io/levels/1/challenges/1) - Interactive git tutorial. Good for 1st time practice. Covers adding, history, status, committing, branching, pushing, pulling, merging, checkout, but at a fairly basic level.

[Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/) - Series of written guides. Quite comprehensive, includes all main topics. The "Getting Started", "Collaborating", and "Collaborating" sections are recommended.


# 3. Robotics Practice - Drive

Most basic thing you can do with a robot is make it drive. Here we create a program that drives a robot using input from a controller. Also learn to connect to and configure the roboRIO.

Main Topics: ArcadeDrive, TankDrive, MechanumDrive, mapping actions to controllers (XBOX), motor controllers (Talon, CANTalon, Jaguar, ect.), CAN and roboRIO ports, CAN subsystem, roboRIO networking, inverting motor(s)

Resources:

[WPIlibs - Getting your robot to drive with the RobotDrive class](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599700-getting-your-robot-to-drive-with-the-robotdrive-class) - How to use the RobotDrive class to drive your robot.

[WPIlibs: Joysticks](https://wpilib.screenstepslive.com/s/4485/m/13809/l/599723-joysticks) - Tip: Joystick means controller. Tells how to get input from controllers.

[WPIlibs: Using actuators (motors, servos, and relays)](https://wpilib.screenstepslive.com/s/4485/m/13809/c/88897) - Tells how to make motors go.

[WPIlibs: Using CAN Devices](https://wpilib.screenstepslive.com/s/4485/m/13809/c/88896) - Section of articles with some descriptions on the usage and functions of the CAN devices used for FRC. Not as tricky as the articles makes it sound. CAN is basically just a separate kind of wire that has different ports (which you have to set up: see [TALON SRX (CANTalon) Software Reference Manual](https://www.ctr-electronics.com/Talon%20SRX%20Software%20Reference%20Manual.pdf)).

[TALON SRX (CANTalon) Software Reference Manual](https://www.ctr-electronics.com/Talon%20SRX%20Software%20Reference%20Manual.pdf) - reference manual for CANTalons. Contains info on how to set up CAN ports.

[WPIlibs: RoboRIO Networking](https://wpilib.screenstepslive.com/s/4485/m/13503/l/242608-roborio-networking) - How to connect to the RoboRIO to set up ports or other configuration. 


# 4. Robotics Practice - Sensors

Here you'll learn how to read and use data from sensors (other than joysticks/controllers).

[FRC Programming Done Right: PID Control](https://frc-pdr.readthedocs.io/en/latest/control/pid_control.html) - good basic explanation of PID control, what is is, how it works, and what it's used for.

[PID Control - A brief introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) - The best explainer video for PID control I've found. Still tricky, and you might not understand it completely, but it'll definitely help and should be watched.

[Simple Examples of PID Control](https://www.youtube.com/watch?v=XfAt6hNV8XM) - Part 2 of above video. Watch them both.

[WPILib: Sensors](https://wpilib.screenstepslive.com/s/currentCS/m/java/c/88895) - Section of articles with descriptions of the (most) types of sensors used in FRC and how to use them.

# 5. Robotics Practice - Subsystems

All robots are have subsystems. Shooters, arms, ball-picker-uppers, et cetera. Here you'll learn how to program them and how to organize them in your code

# 6. Robotics Practice - Autonomous

All FRC games have an autonomous period, where the robot must act without input any outside input (no human control). Here you'll learn how to precisely move the robot the way you want using sensors and pre-programmed sequences of command, as well as how to choose which autonomous mode you're want to use. Some principles of autonomous control can be used in teleop for advanced functions.

[WPIlibs: Choosing an autonomous program from SmartDashboard](https://wpilib.screenstepslive.com/s/currentCS/m/smartdashboard/l/255419-choosing-an-autonomous-program-from-smartdashboard) - how to write the code to let you choose an autonomous program from SmartDashboard.

# 7. Robotics Practice - Vision

Vision processing using python openCV on an onboard Rasperry Pi.

links to come

# Miscellaneous

[WPIlibs: Imaging your roboRIO](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio) -  Imaging the RoboRIO. What it sounds like. You ever install Windows on a new computer? It's like that, but it's not Windows and it's on a RoboRIO.
