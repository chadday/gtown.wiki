# Using Python and Tesseract to OCR pdfs
An introduction to optical character recognition of PDFs using Python and Tesseract 

## Installation 
To get up and running, first we'll need to install a few things. 

First, let's install Tesseract. On a Mac, I would suggest using homebrew. 

```
brew install tesseract
```

Now install PyOCR using pip.
```
pip3 install pyocr
```
And now we'll have to install wand, Imagemagick and ghostscript so we can process images. 
```
pip3 install wand
```
Here's ImageMagick
```
brew install imagemagick@6
ln -s /usr/local/Cellar/imagemagick@6/6.9.10-9/lib/libMagickWand-6.Q16.dylib /usr/local/lib/libMagickWand.dylib
```
And Ghostscript
```
brew install ghostscript
```

## Getting started

## Credits
