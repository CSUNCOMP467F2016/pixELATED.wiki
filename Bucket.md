By: Kyung T Yu
***
Quick Description:
Bucket tool, also known as flood fill, is a tool that fills a wide area with single color. 
***
Features:
Color Picker: Bucket tool uses the same color picker as the brush tool. It uses farbtastic color picker which visually represents the colors and returns the color hex value of the selected color.

Color Check Algorithm: This bucket tool uses color check algorithm to find the correct area for color fill. The algorithm works by learning the color value of the clicked pixel, then checking surrounding pixels for similar color value and after it has completed its search, replacing the area's color with the color hex value selected by the farbtastic color picker. The order in which the pixels are checked is that from the selected pixel, it searches most up pixel for similar color value, then vertically checks every pixel downwards until it hits a pixel whose color value is not similar. While it checks down pixel, if the left or right pixel is also similar color value, it leaves a notice but will do so only once to save process space. After the vertical search is complete, it repeats the vertical search with every pixel that has a notice. This algorithm was initially found in this site (http://www.williammalone.com/articles/html5-canvas-javascript-paint-bucket-tool/) which also have better explanation of the algorithm

Color Similarity: This process determines how the system determines whether the color values are similar or not. Higher the value, more lenient the system is in similarity. Exact similarity check is done by subtracting the two color values, taking the absolute value of it, and if that value is less than or equal to the similarity value, the 2 color value is returned as similar, if not, then not similar.

Color Fill Algorithm: Color fill algorithm is the process that carries out the coloring of the canvas once all the steps above are complete. This bucket tool colors every pixels seperately using fillRect function adjusted by fillStyle function. fillStyle function is defined by color hex value in farbtastic color picker and pixel location is provided by color check algorithm.