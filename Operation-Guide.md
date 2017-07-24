On this page, we will describe general operations of the centering (vertical pulling) program, including the basics of the how the centering program works, how to set parameters for different biomolecules, the different modes for centering and what actions the program can take once you have a vertical pulling geometry.

# Overview of the how the centering program works
1. Upon clicking the start button, the program reads the current deflection (which will be used as an offset for force calculations) and then starts a force ramp (moving the tip into the surface at constant velocity, keeping the tip in contact with the surface, and then retracting with a constant velocity).  Upon retracting away from the surface, if a molecule is attached to the surface it will apply a force onto the cantilever.  If it exceeds the force on the molecule trigger, it will engage the centering algorithm.  If not, then it will execute engage any utilities that are checked (ie search grid, zero the pd, invols check) and then start the centering program again.  
2. If the molecule trigger engages, the centering algorithm will proceed.  First it will engage a constant force circle and then use that information to determine the direction towards the molecular attachment point.
3. Next, a series of steps (at constant force) towards the molecular attachment point are executed.  This stops once the z stage motion changes directions, indicating that we have passed the molecular attachment point.
4. A series of crosses (at constant force) are executed.  The resulting parabola is fitted to find the minimum point, which is the molecular attachment point where you will have a vertical pulling geometry.
5. The program will now move you to the vertical pulling location and execute the found center action.

# Determining parameters for centering algorithm
We have generally found that the circle radius, steps and cross are usually set at 0.25 the contour length of the molecule under study.  We recommend that you use the quick settings as a guide for different molecule constructs and then fine tune the settings for your specific molecule under study.

# Different centering modes
For molecules with long persistence lengths, such as DNA, you should use the "Full Centering" mode.  For molecules with short persistence lengths, such as proteins and polyproteins, you should use the "Just Fine Centering" mode.  

# Found Center Actions
These are the various actions that you can do once the vertical pulling location has been found. The most commonly used modes will be "Force Ramp" for doing dynamic force spectroscopy measurements and  "Ramp then clamp" for touching off the surface and then doing a force clamp. 