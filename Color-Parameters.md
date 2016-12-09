# Color Parameters (Hue, Saturation, Brightness, Contrast) Tools

## Tool

The color parameters tools are broken into two tools in the application: one for hue and saturation, and another for brightness and contrast. 

Function: The color parameters lets you alter the color parameters of an image with a slider. Each slider covers the full range of its respective color parameter. Each tool also lets you save with a **Commit** button and **Reset** the color parameters to their initial state. 

## About

### Color Spaces
![HSL Cylinder](https://upload.wikimedia.org/wikipedia/commons/b/b6/HSL_HSV_cylinder_color_solid_comparison.png)
The above cylinder depicts the HSL color space, which consists of hue, saturation, and lightness.

The RGB color space can be represented in the HSL color space. The algorithm behind these tools all involve converting every pixel in the given image from RGB and HSL, and back. By default, the pixel data of an image is saved to the JavaScript canvas in RGB, thus the need for the conversion. This is handled by the Caman library. 

### Hue 
The "attribute of a visual sensation according to which an area appears to be similar to one of the perceived colors: red, yellow, green, and blue, or to a combination of two of them". Hue is visually what color the image amplifies. The Hue value represents some color that will be amplified. 
 
### Saturation
The "colorfulness of a stimulus relative to its own brightness". The saturation visually affects how colorful the image is. Low saturation will make the image converge to a grayscale; high saturation will make it diverge from this. 

### Brightness
The "attribute of a visual sensation according to which an area appears to emit more or less light". Brightness is not the same as lightness, which is a dimension in the HSL color space. The lightness is the "brightness relative to the brightness of a similarly illuminated white".

### Contrast
The difference is a measure of difference between black and white in an image. Contrast basically makes the colors in the image visually sharper. 