## Op Mode Basic Structure
![OP Mode Header](https://github.com/schaedelm/ftc_app/wiki/img/img1.png)
At the top of the class declaration there is an annotation `@TeleOp` signifying that the class attached is an Op Mode. Which is a basic set of instructions that the Driver Station sends to the robot controller to be interpreted. The second line in which the class is declared `public class MotorTest extends LinearOpMode {` inherets properties from `LinearOpMode` that allows us the programmer to interface with the robot in a much better fashion. The third line `private DcMotor MotorTest;` declares a DcMotor variable that allows us to access properties of the motor.
![runOpMode method](https://github.com/schaedelm/ftc_app/wiki/img/img2.png)
![OpModeIsActive Loop](https://github.com/schaedelm/ftc_app/wiki/img/img3.png)
