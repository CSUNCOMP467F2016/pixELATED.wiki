# Crop by Jose Perez

The Crop tool gives the user control of a resizable rectangular crop box that can be moved around the image. Once the user is happy with the selection they have made they are able to crop the image and replace the visual canvas with the cropped image. The newly cropped image is adjusted to fit the size of the visual canvas while trying to keep the best resolution that it can at a 16/9 ratio.

The tool was built using an open source javascript library [CropperJS](https://github.com/fengyuanchen/cropperjs).
How it works is once the tool has been selected from the toolbox, a crop box object is made that once it stops detecting movement it stores the area selected into a new canvas. Once the user is happy with their selection they are able to replace the image with the crop selection. This is done by converting the object data of the selection to an image with a temporary image URL that replace the original canvas image source once the user hits the crop button. 