The centering program was designed to ensure a vertical pulling geometry for single molecule force spectroscopy measurements on an AFM.  Here we present a brief discussion of how we accomplish this.  Please see the scientific publication for full details and results associated with this project.

The main principle behind the centering program is that when a molecule is under constant force on an AFM, the motion of the AFM tip is constrained to a hemispherical shape.  The minimum point of that hemisphere is the place where you have a vertical pulling geometry.  Thus, the goal of the centering program is to put the molecule under constant force and then find the minimum point of this hemisphere.  

We find the minimum of the hemisphere with an efficient 3 step algorithm.
1. We execute the motion of a circle in the lateral direction.  The resulting circle will "tilt" in the direction towards the minimum.
2. We take large steps in the direction of the minimum point.  When the z position stops decreasing in value, we go back to the lowest value of z.  
3. We raster scan a cross along the x and y axis of the piezo scanner.  This results in parabolas, whose minimum point is the minimum of the hemisphere.  We fit to these parabolas and find the minimum point.  

![centering diagram](https://github.com/robwalder/Centering/blob/master/CenteringDocumentation/Diagram%20of%20Centering%20Procedure.jpg)

We note that for proteins, one only needs to do the last step of the algorithm, because of their low persistence length