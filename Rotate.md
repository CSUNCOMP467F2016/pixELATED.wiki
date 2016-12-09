By: Kyung T Yu
***
Rotate Tool:
Rotate tool rotates the image on the canvas by the angle given.
***
Rotate tool rotates the canvas by using rotate function built in to the javascript canvas object. it uses rotate function with the angle degree which can be inputted by the user. If the degree is 0 or 360, nothing happens to the image.

When rotate tool is used for the first time, the canvas is resized to a square with each width calculated by (canvas.width^2)+(canvas.height^2)=(newCanvas.width^2). This is done in order to avoid the image edges being cut off when it goes outside of the canvas range. This process is only done on first use of the rotate tool.