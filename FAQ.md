If (someone asks us a question >= 3 times || the answer to a question changes >= 3 times) {
document the Question and answer here please
}



|Question|Answer|Supporting Links|
| ----------- | ----------- |-------------- |
| What are all the sensors on the robot?| **A:** 4 CANCoders, 2 Limit Switches, 10 SparkMaxes, 2 TalonFXes, NavX Gyroscope| |
| Where are they Located physically?  | **A:** There is one CANCoder centered on the top of each sweve module, Two SparkMaxes for each swerve module, perpendicular to the placement of corresponding Serve Modules connected to the chassis, parallel to each other, about an inch away from the swerve mdule itself and each other. Two Sparkmaxes attached to the EndEffector. Two TalonFXes on the spool at the bottom of the elevator. Two Limit Switches at the bottom of the elevator, and a Gyroscope on the center of the robot| |
| Which physical Port should a sensor be plugged into? | **A:** CANCoders, TalonFXs, SparkMaxes should be linked to the CAN Bus, Limit Switches should go into the Digital Input Output (DIO) Ports, NavX Plugged into RIO MXP port | |
| What Id do we give the sensor in our code?  | **A:** _Module 0:_ Turn SparkMax - 3 Drive SparkMax - 4 CANCoder - 2, _Module 1:_ Turn SparkMax - 6 Drive SparkMax - 7 CANCoder - 5, _Module 2:_ Turn SparkMax - 9 Drive SparkMax - 10 CANCoder - 8, _Module 3:_ Turn SparkMax - 12 Drive SparkMax - 13 CANCoder - 11, _Elevator:_ TalonFXes - 14 and 15 LimitSwitches - N/A, _Wrist:_ - SparkMax 16, _EndEffector:_ - SparkMax 17, _Gyroscope:_ N/A| |
| Which subsytems import or directly use a sensor?  | **A:** All of them? (Drive, Pose, Gyro, Elevator, Wrist, Endeffector, Vision)| |


