By: Kyung T Yu
***
Erase Tool & Clear Canvas Tool:
Erase tool and clear canvas tool are similar in process. Erase tool erases the area given by mouse function while clear canvas tool erases the whole canvas.
***
Features:
Both tools use clearRect function to empty the canvas in selected areas, the only difference between the two tools is the algorithm in how the areas are selected. 

Erase tool uses mouse function to get the area. The mouse function is same as brush tool as it continuously updates points as the mouse moves and draws a line between points. Because the points are updated in fast manner, it is hard to actually make out the lines between the points. All areas that are drawn is erases.

Clear canvas tool is simpler as it simply empties the whole canvas, the area selection does not need any algorithms.