### What is Image?
* An image is a picture that has been created or copied and stored in electronic form. 
* In the context of signal processing, an image is a distributed amplitude of color(s)
* Images may be two-dimensional, such as a photograph or screen display, or three-dimensional, such as a statue or hologram. 

* An image is defined as a two-dimensional function,F(x,y), where x and y are spatial coordinates, and the amplitude of F at any pair of coordinates (x,y) is called the intensity of that image at that point. When x,y, and amplitude values of F are finite, we call it a digital image. 
* In other words, an image can be defined by a two-dimensional array specifically arranged in rows and columns. 
* Digital Image is composed of a finite number of elements, each of which elements have a particular value at a particular location.These elements are referred to as picture elements,image elements,and pixels.A Pixel is most widely used to denote the elements of a Digital Image.

### Types of an image
* BINARY IMAGE– The binary image as its name suggests, contain only two pixel elements i.e 0 & 1,where 0 refers to black and 1 refers to white. This image is also known as Monochrome.
* BLACK AND WHITE IMAGE– The image which consist of only black and white color is called BLACK AND WHITE IMAGE.
* 8 bit COLOR FORMAT– It is the most famous image format.It has 256 different shades of colors in it and commonly known as Grayscale Image. In this format, 0 stands for Black, and 255 stands for white, and 127 stands for gray.
* 16 bit COLOR FORMAT– It is a color image format. It has 65,536 different colors in it.It is also known as High Color Format. In this format the distribution of color is not as same as Grayscale image.
* **Note:** A 16 bit format is actually divided into three further formats which are Red, Green and Blue. That famous RGB format. 
### Image Formats
* JPEG (Joint Photographic Experts Group) 
* GIF (Graphics Interchange Format)
* PNG (Portable Network Graphics) 
* SVG (Salable Vector Graphics)
* TIFF (Tag Image File Format)
### Image-Manipulation Operations
* Image-manipulation programs either transform the information in the pixels or alter the arrangement of the pixels in the image.
* Rotate an image
* Convert an image from color to grayscale
* Apply color filtering to an image
* Highlight a particular area in an image
* Blur all or part of an image
* Sharpen all or part of an image
* Control the brightness of an image
* Perform edge detection on an image
* Enlarge or reduce an image’s size
* Apply color inversion to an image
* Morph an image into another image
### The Properties of Images
* The coordinates of the pixels in this two-dimensional grid range from (0, 0) at the upper-left corner of an image to (width - 1, height - 1) at the lower-right corner, where width and height are the image’s dimensions in pixels.
### PIL - Image processing Library in python 
### open and show an image
```python
from PIL import Image
im1 = Image.open("lena_gray.gif")
im1.show()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena1.png" height=300 width=300></img>

### plot an image using matplotlib.pyplot
```python
from PIL import Image
import matplotlib.pyplot as plt
im1 = Image.open("lena.jpeg")
plt.imshow(im1)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena2.png" height=300 width=300></img>

### Image Properties - how to access it
```python
from PIL import Image

im1 = Image.open("lena.jpeg")
print(im1.format)
print(im1.size)
print(im1.width)
print(im1.height)
```
* Output -- Spyder IDE
```python
runfile('/home/blrk/python/image/image_properties.py', wdir='/home/blrk/python/image')
JPEG
(220, 220)
220
220
```
### Save image 
```python
from PIL import Image

im1 = Image.open("lena.jpeg")
im1.save("duplicate_lena.jpeg")
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena3.png" height=300 width=300></img>

### Changing the Image Size
```python
from PIL import Image

im1 = Image.open("lena.jpeg")
im1.save("duplicate_lena.jpeg")
print("size of original Leena JPEG image", im1.size)
im2 = im1.resize((220,110))
im2.save("leena-resized.jpeg")
print("size of original Leena JPEG image", im2.size)
```
* Output
```python
runfile('/home/blrk/python/image/resize.py', wdir='/home/blrk/python/image')
size of original Leena JPEG image (220, 220)
size of original Leena JPEG image (220, 110)
```
### Rotate the image
* rotate(angle) - This method returns a copy of this image, rotated the given number of degrees clockwise(negative angle) or counter clockwise(positive angle) around its centre.
```python
from PIL import Image
import matplotlib.pyplot as plt
im1 = Image.open("lena.jpeg")
rotated_im = im1.rotate(-90)
plt.imshow(rotated_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena4.png" height=300 width=300></img>

### Convert an Image to Black and White
* convert(‘L’) function used to change the color image to black and white.
```python
from PIL import Image
import matplotlib.pyplot as plt
im1 = Image.open("lena.jpeg")
bw_im = im1.convert("L")
plt.imshow(bw_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena5.png" height=300 width=300></img>

### Converting an image to gray scale
* convert(‘LA’) function is used to convert a color image to grayscale.
```python
from PIL import Image

im1 = Image.open("lena.jpeg")
gray_im = im1.convert("LA")
gray_im.save("gray-leena.png")
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena6.png" height=300 width=300></img>

### Flip an Image - FLIP_TOP_BOTTOM
* transpose() – method is used to flip an image.
```python
from PIL import Image
import matplotlib.pyplot as plt

im1 = Image.open("lena.jpeg")
flip_im = im1.transpose(Image.FLIP_TOP_BOTTOM)
plt.imshow(flip_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena7.png" height=300 width=300></img>

### Flip an Image - FLIP_LEFT_RIGHT
* transpose() – method is used to flip an image.
```python
from PIL import Image
import matplotlib.pyplot as plt

im1 = Image.open("lena.jpeg")
flip_im = im1.transpose(Image.FLIP_LEFT_RIGHT)
plt.imshow(flip_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena8..png" height=300 width=300></img>

### Crop an Image
```python
from PIL import Image
import matplotlib.pyplot as plt

im1 = Image.open("lena.jpeg")
area = (90,90,150,150)
crop_im = im1.crop(area)
plt.imshow(crop_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena9.png" height=300 width=300></img>

### Blur the image
* filter(GaussianBlur(radius=value)) – used to make blur effect, radius decides the intensity of blur
```python
from PIL import Image
from PIL import ImageFilter
import matplotlib.pyplot as plt

im1 = Image.open("lena.jpeg")
blur_im = im1.filter(ImageFilter.GaussianBlur(radius=4))
plt.imshow(blur_im)
```
* Output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/leena10.png" height=300 width=300></img>

