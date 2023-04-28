# What are Auto Groups
Auto groups are used to run a certain auto process by scheduling a sequence of commands to run sequentially or parallel depending on which class they extended. The class they extend are apart of the `CommandGroupBase` class. While these are typically done for autonomous to make it easier and break down the code to avoid repetition, these can be used as normal commands. Let's have a look!
***
# Types of `CommandGroups`
1. `ParallelCommandGroup`
   * Runs multiple commands simultaneously until **all** have reached their end goal (aka the isFinished command returns true)
2. `ParallelDeadlineGroup`
   * Runs multiple commands simultaneously until **a specific command** has reached it's end goal
3. `ParallelRaceGroup`
   * Runs multiple commands simultaneously until **one** have reached their end goal
4. `SequentialCommandGroup`
   * Runs multiple commands one at a time, moving onto the next once the current command has reached it's end goal
***
# Creating `CommandGroups`
`CommandGroupsBase` are an extension of `CommandBase` (this is the class used to create normal commands), however you do not need all the functions. The only thing that you will need is a `constructor`. <br>
In that constructor, you'll need to pass in all the subsystems that the commands need along with other variables (ex: joystick) <br>
Then in the constructor, add the command `addCommands()`, in which you will input all the commands the command group will use. <br>
And that's it! Nothing else, you're done. Congrats, but there are some things to note.
***
# Things to note
1. I need to confirm this but I'm fairly certain that like the Command class, Command Groups' constructors are called once the robot is started (or new code has been pushed onto the rio). So keep this in mind when creating the class