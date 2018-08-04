## Op Mode Basic Structure
![OP Mode Header](https://github.com/schaedelm/ftc_app/wiki/img/img1.png)

At the top of the class declaration there is an annotation `@TeleOp` signifying that the class attached is an Op Mode. Which is a basic set of instructions that the Driver Station sends to the robot controller to be interpreted. The second line in which the class is declared `public class MotorTest extends LinearOpMode {` inherets properties from `LinearOpMode` that allows us, the programmer, to interface with the robot in a more efficient fashion. The third line `private DcMotor MotorTest;` declares a DcMotor variable that allows us to access properties of the motor.

![runOpMode method](https://github.com/schaedelm/ftc_app/wiki/img/img2.png)

The runOpMode method is executed when the OpMode is initialized. Next the MotorTest variable is assigned a motor from the Hardware Map. Then telemetry data is sent to the driver station that the OpMode is running. Finally the Linear Op Mode is paused until start has been pressed.

![OpModeIsActive Loop](https://github.com/schaedelm/ftc_app/wiki/img/img3.png)

A variable of `tgtPower` is declared to hold the power level of the motor. The while loop is the guts of the OpMode. Most of your instructions will most likely fall in there, as this is what gets executed when the OpMode is initialized. The `telemetry.addData()` statements send status updates to the Driver Station.

That is all to the most basic OpMode. Obviously it can get more complicated depending on the actual build of the robot. For your reference here is a complete picture of the MotorTest OpMode.

![Complete MotorTest OpMode](https://github.com/schaedelm/ftc_app/wiki/img/img4.png) 