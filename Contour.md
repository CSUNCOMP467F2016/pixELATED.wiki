By: Kyung T Yu
***
Contour Tool:
Contour tool finds a wide area in a similar fashion as a bucket tool for additional functions. Currently, only cropping function is available.
***
Features:
Both the color check and color similarity algorithm is exactly same as bucket tool. Please check the bucket tool page for the additional details *[Bucket](Bucket). One main difference is that instead of using color fill algorithm, contour tool instead adds the checked pixels as reference to a stack which can be accessed by any other functions below.

Any additional features can be called after the above 2 process is complete. As of now, only crop option is available. Crop feature empties the canvas and redraws the image with the stored values in the stack.