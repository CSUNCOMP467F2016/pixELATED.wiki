This tool converts the canvas file in to a downloadable ".png" file. 
***

This tool is created using jQuery. The tool first selects a target which is the canvas image. By using the code attr we are able to get the attributes of the canvas, and are then able to assign it where we want it to go. When the user clicks on the tool the target from dataurl is sent to and changed to a link and saved as a .png which essentially exports the canvas with that attribute. This limited tool was used because we did not have a server setup, and a devnull would not work in this case. The orignial tool  would use an algorithum to convert the canvas to a mime type. A list of mime types  of images can be found online. Once this mime type image is created the code can easily convert and download the image as a given type. We were limited to our servers. 

-Mohammad Arshad