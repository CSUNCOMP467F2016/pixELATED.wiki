# Color Parameters (Hue, Saturation, Brightness, Contrast) Tools
_By: Jack O'Neil_

## Tool

The color parameters tools are broken into two tools in the application: one for hue and saturation, and another for brightness and contrast. 

Function: The color parameters lets you alter the color parameters of an image with a slider. Each slider covers the full range of its respective color parameter. Each tool also lets you save with a **Commit** button and **Reset** the color parameters to their initial state. 

## About

### Color Spaces
![HSL Cylinder](http://i.imgur.com/wVAHT.jpg)

The above cylinder depicts the HSL color space, which consists of hue, saturation, and lightness.

The RGB color space can be represented in the HSL color space. By default, the pixel data of an image is saved to the JavaScript canvas in RGB, thus the need for the conversion in the hue tool. This is handled by the Caman library. 

Before delving into descriptions of each color parameters, we can make some simple observations of the above representation of the HSL color space. Notice that the edges of the cylinder, which are of high saturation, are the most colorful; conversely, as you go towards the center of the cylinder, where the saturation is low, the color seems more greyish. Then as you rotate around the cylinder, the color changes. This color change is represented by the hue. 

### Hue 
The "attribute of a visual sensation according to which an area appears to be similar to one of the perceived colors: red, yellow, green, and blue, or to a combination of two of them". Hue is visually what color the image amplifies. The Hue value represents some color that will be amplified. 
 
### Saturation
The "colorfulness of a stimulus relative to its own brightness". The saturation visually affects how colorful the image is. Low saturation will make the image converge to a grayscale; high saturation will make it diverge from this. 

![Saturation example](http://spiff.rit.edu/classes/phys301/lectures/false_color/saturation.jpg)
Here is a sample demonstration of how the saturation value affects an image. 

### Brightness
The "attribute of a visual sensation according to which an area appears to emit more or less light". Brightness is not the same as lightness, which is a dimension in the HSL color space. The lightness is the "brightness relative to the brightness of a similarly illuminated white".

### Contrast
The difference is a measure of difference between black and white in an image. Contrast basically makes the colors in the image visually sharper. 

## Algorithms
Each color parameter involves a different algorithm. 

Hue begins with taking the pixel data of the image (which is in RGB), and converting the data to HSL. Then the HSL values are edited appropriately. Finally, the altered HSL values are converted back to RGB, and the visual canvas is updated with the updated RGB values. [here](http://www.niwa.nu/2013/05/math-behind-colorspace-conversions-rgb-hsl/) is a more rigorious breakdown of the RGB-to-HSL conversion. 

The algorithm for hue, and the other tools, used by Caman can be found [here](https://github.com/meltingice/CamanJS/blob/master/src/lib/filters.coffee).

## Bugs :(

After you commit changes in a color parameters tool and exit, the changes will carry through with every other tool _except the color parameters tools_. In practice, you can currently only use the color parameter tools once if you don't want to lose changes. This is a problem with Caman not being able to remove its initial canvas successfully even after the tool terminates. 