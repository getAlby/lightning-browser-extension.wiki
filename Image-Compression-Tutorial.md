## Why
+ In order to keep the extension size small and reduce loading times, we need to compress image files.

## ToC
+ [1. Make sure you're using the right image format](#1-make-sure-youre-using-the-right-image-format)
+ [2. Compress the image](#2-compress-the-image)
+ [3. Check results](#3-check-results)
+ [Instructions for ImageOptim](#imageoptim)
+ [Instructions for TinyPNG.com](#tinypngcom)
+ [Instructions for SVGOMG](#svgomg)

## 1. Make sure you're using the right image format
  + is it a photo or a regular shape?
    + photo: <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/John_Rambo.jpg/440px-John_Rambo.jpg" width="100" alt="Rambo photo">
    + regular shape: ![Rambo logo](https://upload.wikimedia.org/wikipedia/commons/2/29/Rambo1-logo.svg)
  + use **JPEG** for photos.
  + use **SVG** for regular shapes. SVGs are smaller than PNGs and can be infinitely scaled without losing quality.
    + SVGs with lots of details and effects, such as drop shadows, can be larger than PNGs. Make sure to compare the PNG file size to the transport-compressed SVG file size (gzip, or on our server even [Brotli](https://en.wikipedia.org/wiki/Brotli)). By transferred data, the SVG is a usually a lot smaller (at better quality) than the PNG. SVGOMG shows gzip-compressed SVG file sizes by default.
  + use **PNG** for regular shapes we cannot get as SVGs.
      
## 2. Compress the image

### 2.a Compressing SVGs
+ check that the SVG file is not a **fake SVG** that only wraps a JPEG or PNG file.
  + Fake SVGs can be spotted by their unusually large size. E.g. when most SVGs are 3-10kB but one is 40-300kB.
  + Open suspected fake SVGs in a text editor and check for something like `<image ... xlink:href="data:image/png;base64,iVBORw0KGgoA...`, which means it's a fake SVG.
  + Fake SVGs should be replaced with a real SVG or converted to PNG/JPEG. You can copy the full `data:...` string and enter it in your browser's URL bar. Then save the PNG/JPEG with `File > Save Page as...`.
+ Compress SVGs with [SVGOMG](#svgomg).

### 2.b Compressing JPEGs and PNGs
+ **check the image file's resolution**. Can it be downsampled or do we really need a 2,000 x 2,000px logo?
  + to find out the desired resolution, inspect the DOM element's size and **multiply it by 2** (since CSS pixels shown in the inspector don't correspond to image pixels on modern high-resolution displays):

      <img width="556" alt="image" src="https://user-images.githubusercontent.com/100707419/218064886-8bd2bc7f-5fc7-4ec5-8001-a736d39ca972.png">
    
    + Here the PNG should be 134px * 2 x 60px * 2 = **268px x 120px** large.

#### Compressing PNGs
+ first compress the PNG with [tinypng (➡️ instructions)](#tinypng).
+ then compress it with [ImageOptim (➡️ instructions)](#imageoptim). Skip this step if you cannot run ImageOptim. TinyPNG is the more important compression.
+ **optional**: repeat this process at least once for up to 10% extra savings.

#### Compressing JPEGs
+ compress JPEGs with [ImageOptim](#imageoptim).

## 3. Check results
+ carefully compare the compressed files with their originals, e.g. in an image viewer or your browser. Github's pull request pages also offer a good interface for this but if you can, don't commit large originals in the first place so the repo doesn't get blown out of proportion.

---

## ImageOptim
+ if you're on a Mac, you can download [ImageOptim](https://imageoptim.com/mac) to compress PNGs (**lossless**) and JPEGs (slightly lossy).
+ my settings are as follows:
  1. <img width="1306" height="790" alt="image" src="https://github.com/user-attachments/assets/889d7071-733e-4dc1-b4d1-b132b1640623" />
  2. <img width="1302" height="776" alt="image" src="https://github.com/user-attachments/assets/b5713457-baf4-4e73-8e69-43a603c9f774" />
  3. <img width="1314" height="786" alt="image" src="https://github.com/user-attachments/assets/30cd03e1-514f-49e8-ac62-8b1cf1a1d3aa" />

+ JFYI:
  + ImageOptim replaces files that you drag into it. Make sure to only feed it copies or files under git version control so you don't lose the uncompressed originals.

## tinypng.com
+ [tinypng.com](https://tinypng.com)
+ drag and drop files into it
+ check compression rate
+ download files
+ also compress images with [ImageOptim](#imageoptim), which usually saves a few more bytes.

## SVGOMG
+ [jakearchibald.github.io/svgomg](https://jakearchibald.github.io/svgomg)
+ zoom into the image by holding Command + mouse wheel
+ drag the "number precision" and "transform precision" sliders all the way to the left
+ toggle the "show original" switch back and forth to check for changes
  + usually there will be slight or very noticeable geometry changes. Gaps might appear or shapes can be altered. Only very simple SVGs have no changes when the sliders are all the way to the left.
+ increase the "number precision" slider to the right. Step by step until no changes to the original appear anymore, or the changes are so minimal that they won't matter for your purposes (e.g. if the image is shown at only very small sizes):
  1. Number precision 0: changed geometry:
    ![](images/svgomg-example-01.png)  
    ![](images/svgomg-geometry.gif)
  2. Number precision 1: with gaps:
    ![](images/svgomg-example-02.png)
  3. Number precision 2: all good now:
    ![](images/svgomg-example-03.png)
+ download the file and make extra sure "show original" is not active because if it is the original, uncompressed file will be downloaded. If you can see how much smaller the new file is next to the download button everything is fine:
  ![](images/svgomg-download.png)
+ I leave all other settings at their default. Some might save additional space but then you risk having a broken SVG in some browsers. 