# Mirror Tool By Jose Perez

Mirror gives the user the two options to either flip the image vertically or horizontally. The canvas is redrawn each flip and if a new tool is selected the last orientation of the image is saved so the user can continue to manipulate the image as they like.

The way it works is by taking either the canvas X or Y scale and position properties depending on if your flipping horizontally or vertically. For example if you were flipping vertically the function would be called to multiply the canvas X-position and X-scale by -1 to reverse the orientation of the image along that axis. The image may be flipped around as many times as the user likes but once a new tool is selected the image will stay in the last orientation it was in.
