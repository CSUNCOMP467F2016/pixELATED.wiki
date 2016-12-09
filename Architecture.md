COMP 467: Multimedia System Design
pixELATED (Image Editor Project)


[Architecture Doc](https://docs.google.com/a/my.csun.edu/document/d/1J-POOyBSsImax1t2euUXOHUlodp3iWENzi16iUct1ak/edit?usp=sharing)

*Note requires .csun.edu email to view

Architecture Document


Last Revised: 13 October, 2016


Hainam Tran  
Imran Poswal  
Jack O’Neil  
Jose Perez  
Khalid Alrubaiee  
Kyung T. Yu  
Mohammad Arshad  
Christom Silva  
Tariq Soliman  










































GUI/Usability/Presentation Consistency:  





Above is an example of the web based editor that we plan to implement over the next two weeks. We want it to be easy enough to use so that someone can just start editing but also may include instructions that will be beneficial to all users. Our GUI resembles a familiar layout to other popular products such as Microsoft Paint.


Functional Requirements:  
* Magic Wand: Dependent on select tool
* Change Shape/Part color:
* Blend: 
* Fuzzy:
* Clear Edges:
* Saturate:
* Change Brightness:
* Scale:
* Rotate:
* Remove Noise:
* Crop:
* Transpose:
* Move:
* Erase:
* Clone:
* Reverse:
* Reflect:
* Move:
* Fix Doctor’s Writing:
* Upload; Download:
* Export into Different Format:


Code Structure:  
* Model: The model in our case would be the drawing area which is implemented by a Canvas object in javascript
* View: When a tool is selected from our toolbar the user can then use the selected tool to manipulate the image somehow. When the user uses the selected tool the function of that tool will begin to change the image.
* Controller: Our controller is the toolbar to the side which allows the user to perform their selected function on the image. ToolController.js is where new tools need to be added so they can be accessed from the toolbar. It also manages which tool is selected and handles the switching between tools.
	     
Code Convention:  
* Indentation: 2 spaces, no tabs
* Line length: No more than 80 characters per line. 
* Naming: Object classes are capitalized (ex. ToolController)
* Naming: Variables are camel cased (ex. camelCased)
* Naming Convention: For tools are uppercase name of tool followed by uppercase Tool (ex.’BrushTool’)
* Tool Classes: Placed under the “Tools” directory
* Comments: Consistent commenting.
* Single quotes rather when double when possible
* Parameters adjacent to parentheses are separated by a space.


Performance Requirements:  
* All functions should run with no noticeable delay (>1 second). 
* Maximum image size accepted will be 4000 x 3000 pixels.
* Images should keep the original resolution when uploaded to our site.
* Users should be able to upload and edit .JPG and .PNG format files.
* Users should be able to save newly edited image to their local computer.
* Scaling the image should not alter its aspect ratio.


Error Handling:  
* Stop the current process and undo the actions caused by faulty actions: warn user 
* Repeated error of same tool consecutively should temporary block the faulty tool in order to prevent unnecessary memory usage.


Scope of P.O.C. (2 Weeks): 
* Software will handle picture files (.JPG, .PNG only; more file types will be accepted in later versions).
* Basic user interface with core functionality:
* Upload and save functionality
* Selection
* Crop
* Move
* Rotation
* Be able to switch tools that have been implemented
* Some of the listed tools functioning with some degree of error handling.


Scope of M.V.P. (End of Semester): 
* Friendly User Interface:
  * Good color schemes for GUI.
  * Tools that are intuitive and easy to access.
  * File upload handled by a menu button or by dragging a compatible file over the edit area.
  * Simple tutorial or help menu.
  * All tools shall be functional.



Milestones/Plan:


Milestone  
Deadline  
Notes  
Determine Requirements  
September, 2016  
Completed  
Choose Toolset  
6 October, 2016  
Completed  
Create Architecture Document  
13 October, 2016  


Code Development  
24 October, 2016  
Functionality* and user interface  
P.O.C Testing  
2 November, 2016  
Tests core functionality  
Finished P.O.C.  
3 November, 2016  


Performance Testing  
TBD - 2016  


Finished M.V.P.  
TBD - 2016  




*Functions that are dependent on other functions will be developed first.
