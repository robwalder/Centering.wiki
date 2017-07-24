# Centered Force Pull User Interface Overview

![Centering GUI](https://github.com/robwalder/Centering/blob/master/CenteringDocumentation/CenteringUIScreenShot.jpg)

Above we see the user panels that open upon intializing the centerer force pull program.  From left to right, these panels control (1) the force clamp program (2) The first force ramp that is used by the centering program to detect if a single molecule is attached to our AFM tip (3) the force ramp that is execute when the centering program is finished (4) the main panel that specifically controls the centering program (5) the program that controls the search grid (6) the panel that controls zeroing the photodiode (PD) and (7) the program that controls a ramp that is periodically executed to check the INVOLS (inverse lever arm sensitivity) to make sure the laser spot is not significantly drifting.

Here we will primarily discuss the (2)-(4) since these are most directly relevant to the centering program.  Click the following links to read user documentation on the (1) [force clamp](https://github.com/robwalder/Force-Clamp/wiki), (5) [search grid](https://github.com/robwalder/Cypher-Utilities/wiki/Search-grid), (6) [zero the pd](https://github.com/robwalder/Cypher-Utilities/wiki/Zero-the-PD-wiki), and (7) [check invols](https://github.com/robwalder/Cypher-Utilities/wiki/Check-Invols-wiki) programs.  

# Centering Main Panel

![CFP Main Panel](https://github.com/robwalder/Centering/blob/master/CenteringDocumentation/CFPMainPanel.jpg)

The CFP main panel is divided into 3 sections.  The top section has the main controls for centering program.  The middle section has controls for the name to save the data under, as well as check boxes for running other useful programs.  The bottom section has the start and stop buttons, as well as some useful dropdown boxes. Brief descriptions of all of these controls are as follows...

* Status: Displays the current action that the centering program is executing.
* Circle Radius: The radius of the circle used in step 1 of the centering algorithm
* Fine Centering Max Iterations: The maximum number of times that step 3 will execute.  
* Centering Distance: This is total horizontal length of the cross in step 3.  Divide by 2 for the distance from the trial center point outward.
* Critical fit difference: The program compares the position between subsequent attempts at step 3.  If the difference is less than this value, it has found the center and will execute the Found Center Action.
* Target Force: This is the force the program will hold the molecule at while the centering program runs.
* Found Center Action: This is the action that will occur when the centering program successfully finds the center.  This can be altered using the Found Center Action dropdown menu near the bottom of this panel.
* Centering mode: This is the type of algorithm that will be used to find the center.  For molecules with extended conformations (such as DNA), use the full centering algorithm.  For molecules with compact conformations (such as polyproteins), use the JustFineCentering option, which will only execute step 3 of the general centering algorithm.
* Molecule: Just a place for the user to enter a description of the molecule that is being studied
* Save Name: This is the base name for saving the force ramps and the centering algorithm data.
* Iteration: Number of times the centering program has run.  The Save Name + Iteration will be the directory under which the centering data is saved.  
* Use Search Grid: when checked, the search grid program will run when the centering program or found center action is finished running
* Use Check Invols: when checked, the Check Invols program will run when the centering program or found center action is finished running
* Use Zero the PD: when checked, the Zero the PD program will run when the centering program or found center action is finished running
* Use Preset Pull Velocities: when checked, the centering program will execute a force ramp when finished.  It will automatically select the velocity from a table of pulling velocities and the desired number of pulls at the given velocities.
* Start: This button will start the centering program.
* Stop: This button will safely stop the centering program.  Only use this button to stop the centering program, or you may have errors pop up on the cypher.
* Display Info: You can select a number of useful displays of the different waves used by the centering program.
* Centering mode: You can select whether to do the full centering algorithm or just fine centering (step 3 of the centering algorithm)
* Found Center Action: You can select from a number of different actions to occur when the centering algorithm is successfully completed.
  * Force Ramp: executes a force ramp associated with the centered force ramp panel.
  * Ramp then Clamp: executes a force ramp associated with the centered force ramp panel and then a force clamp associated with the force clamp panel
  * Force Clamp: executes a force clamp associated with the force clamp panel
  * Ramp then Pause: executes a force ramp associated with the centered force ramp panel and then stops running any programs.  
  * Pause: Immediately stops running any programs when the center is found.
  * Force ramp custom callback: executes a force ramp associated with the centered force ramp panel and runs whatever callback the user puts into the centered force ramp panel
  * Move then force ramp: executes a lateral move under constant force and then executes the force ramp associated with the centered force ramp panel.  This should never be used, except if you want to pull at angle on purpose.
* Quick Settings: Loads settings for specific molecules.  Use this to get good starting values for various experiments.

# First Ramp Panel

![First Ramp Panel](https://github.com/robwalder/Centering/blob/master/CenteringDocumentation/CFPFirstRampPanel.jpg)

The First Ramp panel is divided into 2 sections.  The top section has the main controls for the force ramp.  The bottom section has controls for doing a "molecule" trigger.  Basically, this determines if a molecule is attached to the AFM tip and then starts the centering algorithm.

* Surface trigger: Amount of force to press the AFM tip into the surface.
* Force Distance: Distance that the tip is retracted from when it is in contact with the surface
* Approach Velocity: Velocity that the tip approaches the surface with  
* Retract Velocity: Velocity that the tip retracts away from the surface with.  
* Surface Dwell Time: Time spent in contact with the surface.  
* Sample Rate: Frequency that the force-extension data is sampled at.  Must be 50KHz or less.  
* Callback: Procedure that executes when the force ramp is done.
* Molecule Trigger?: When checked, this will determine if a molecule is attached to the surface by looking for a certain amount of force (Molecule trigger force) after a certain distance (No Trigger distance)
* Molecule trigger: Amount of force that determines if a molecule is attached
* No trigger distance: Distance the tip is retract that the molecule trigger will NOT engage.  This is useful to avoid false triggering from adhesion forces.
* Filtered trigger channel: when checked, this will create a special channel that has additional filtering so that noise won't cause false molecule triggers.
* Filter Frequency: Frequency for filtered channel
* Single Force: When pressed, this will execute a force ramp with all of the above settings.  Does not typically need to be used for the centering program.
* View Settings Waves: Will bring up the 2 settings waves for this ramp.

# Centered Ramp Panel

![Centered Ramp Panel](https://github.com/robwalder/Centering/blob/master/CenteringDocumentation/CenteredRampPanel.jpg)

The Centered Ramp panel has the same controls as the first ramp panel.  However, these controls are used for doing a force ramp when the centering program has successfully found the vertical pulling geometry.  Therefore, one does NOT typically use the molecule trigger or filtered trigger channel.  

