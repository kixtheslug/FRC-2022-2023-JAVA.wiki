Commands represent actions the robot can take. Commands run when scheduled, until they are interrupted or their end condition is met. <br><br>

Constructors run once on object allocation. <br>
Initialize methods run once every time a command is scheduled. <br><br>

###### Structure of a Command <br>
* The class extends `CommandBase`
* The constructor runs once on object allocation (only once during the lifetime of the program)
* The `initialize()` method runs once every time a command is scheduled (potentially multiple times during the lifetime of the program)
* The `execute()` method runs once every 20 milliseconds while the command is scheduled <br>
  This is where the bulk of the code for the command process is written <br>
* The `end()` method is called when the command ends
* The `isFinished()` method contains a condition that checks if the command should end or not. It will return `true` if the command should end and `false` if the command is still in progress. <br>
The end condition is written by the user and the method runs repeatedly while the command is scheduled.