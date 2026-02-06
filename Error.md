﻿﻿﻿﻿﻿﻿﻿ERROR ﻿﻿ 1 ﻿﻿ Unhandled exception instantiating robot swervelib.encoders.SparkMaxEncoderSwerve java.lang.RuntimeException: Motor given to instantiate SparkMaxEncoder is not a CANSparkMax ﻿﻿ swervelib.encoders.SparkMaxEncoderSwerve.<init>(SparkMaxEncoderSwerve.java:62) ﻿﻿﻿
﻿﻿﻿﻿﻿﻿ Error at swervelib.encoders.SparkMaxEncoderSwerve.<init>(SparkMaxEncoderSwerve.java:62): Unhandled exception instantiating robot swervelib.encoders.SparkMaxEncoderSwerve java.lang.RuntimeException: Motor given to instantiate SparkMaxEncoder is not a CANSparkMax ﻿
﻿﻿﻿﻿﻿﻿﻿﻿ERROR ﻿﻿ 1 ﻿﻿ The robot program quit unexpectedly. This is usually due to a code error.
  The above stacktrace can help determine where the error occurred.
  See https://wpilib.org/stacktrace for more information.
 ﻿﻿ edu.wpi.first.wpilibj.RobotBase.runRobot(RobotBase.java:400) ﻿﻿﻿
﻿﻿﻿﻿﻿﻿ 	at swervelib.encoders.SparkMaxEncoderSwerve.<init>(SparkMaxEncoderSwerve.java:62) ﻿
﻿﻿﻿﻿﻿﻿ 	at swervelib.parser.json.DeviceJson.createEncoder(DeviceJson.java:82) ﻿
﻿﻿﻿﻿﻿﻿ 	at swervelib.parser.json.ModuleJson.createModuleConfiguration(ModuleJson.java:76) ﻿
﻿﻿﻿﻿﻿﻿﻿﻿ERROR ﻿﻿ 1 ﻿﻿ Could not instantiate robot swervelib.encoders.SparkMaxEncoderSwerve! ﻿﻿ edu.wpi.first.wpilibj.RobotBase.runRobot(RobotBase.java:406) ﻿﻿﻿
﻿﻿﻿﻿﻿﻿ 	at swervelib.parser.SwerveParser.createSwerveDrive(SwerveParser.java:185) ﻿
﻿﻿﻿﻿﻿﻿ 	at swervelib.parser.SwerveParser.createSwerveDrive(SwerveParser.java:145) ﻿
﻿﻿﻿﻿﻿﻿ 	at frc.robot.subsystems.Swerve.<init>(Swerve.java:45) ﻿
﻿﻿﻿﻿﻿﻿ 	at frc.robot.RobotContainer.<init>(RobotContainer.java:29) ﻿
﻿﻿﻿﻿﻿﻿ 	at frc.robot.Robot.<init>(Robot.java:30) ﻿
﻿﻿﻿﻿﻿﻿ 	at edu.wpi.first.wpilibj.RobotBase.runRobot(RobotBase.java:387) ﻿
﻿﻿﻿﻿﻿﻿ 	at edu.wpi.first.wpilibj.RobotBase.startRobot(RobotBase.java:527) ﻿
﻿﻿﻿﻿﻿﻿ 	at frc.robot.Main.main(Main.java:23) ﻿
﻿﻿﻿﻿﻿﻿  ﻿
﻿﻿﻿﻿﻿﻿ Error at edu.wpi.first.wpilibj.RobotBase.runRobot(RobotBase.java:400): The robot program quit unexpectedly. This is usually due to a code error. ﻿
﻿﻿﻿﻿﻿﻿   The above stacktrace can help determine where the error occurred. ﻿
﻿﻿﻿﻿﻿﻿   See https://wpilib.org/stacktrace for more information. ﻿
﻿﻿﻿﻿﻿﻿  ﻿
﻿﻿﻿﻿﻿﻿ Error at edu.wpi.first.wpilibj.RobotBase.runRobot(RobotBase.java:406): Could not instantiate robot swervelib.encoders.SparkMaxEncoderSwerve! ﻿
﻿﻿﻿﻿﻿﻿ ********** Robot program starting ********** ﻿
﻿﻿﻿﻿﻿﻿ NT: Listening on NT3 port 1735, NT4 port 5810 ﻿
﻿﻿﻿﻿﻿﻿ NT: Got a NT4 connection from 172.22.11.1 port 51631 ﻿
﻿﻿﻿﻿﻿﻿ NT: CONNECTED NT4 client 'Dashboard@1' (from 172.22.11.1:51631) ﻿
