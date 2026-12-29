---
title: The fun tidbits of Portable Network Graphics (PNG)!
description: "A quick read on how the png stores and compresses images, lossless"
publishDate: 26 October 2026
tags:
- today I learned
---

In october, I got curious with image compression algorithms especially after watching a computerphile video on `jpeg` compression. So this has become a pet project of mine where I use it to escape from my tutorials lol and also as a service to the failing memory of mine.

## PNG is mini cool

I recently completed my png decoder recently so I have raw pixels for my jpeg work. It was fairly straightforward with a lot of my time going to reading and writing bytes but nothing too complicated since its lossless yknow. My main source of reference was the [libpng docs](https://www.libpng.org/pub/png/pngintro.html). The fun parts of the format is in its lossless compression filters, and interlacing.

## The basic structure
Each image is a file and files are just a series of 1s and 0s which can be represented as bytes. Each of these bytes belong in a "chunk" where each chunk indicates a piece of data in an image. In PNG, each chunk's length is determined in its header.

| field         | size (bytes) | usage |
| ------------ | :---: | ---------: |
| Length       | 4   |  number of bytes in chunk |
| Chunk Type | 4 | identifier for chunk type |
| Chunk data | ?? | the main shyt |
| CRC | 4 | error detection checkum for prev chunk that covers type code and data |

My decoder didn't really care for the errors (ill add it on when im less lazy) but image data mainly exists in `IDAT` chunks and the specifications of the `.png` file in `IHDR`.

### Colours and alpha channels

`IHDR` chunk contains information like the size of the image but more importantly its colour type, filter methods and interlace. Since png supports alpha channels, the parsing of bytes can differ depending on your images colour type which is important for decoders to know.

Say for example an image is a `480x480p`, we can find the byte size of each scanline by calculating ```Row bytes = 1 + (width * bytes per pixel)``` (1 is for the filter byte) that is at the start of every scanline.

![scanlines of an image](./scanline.png)

Bytes per pixel is calculated by bit depth and colour type affecting the way each line is parsed. Okay not that it matters to you if you're not building a decoder but imagine how these information tie together to tell how a decoder should read your image so your stuff doesnt go fucky wucky.

:::tip
bit depth = number of shades each channel can have, 8 bits is 2^8 = 256 shades per channel, 8 bit RGB = 256 (R) * 256 (G) * 256 (B) = 16,777,216 colours!
:::

![50 shades of dawg](./rgb.png)

## How PNG sets up an incremental loading of image

Interlacing is a method which the PNG format employs to load images progressively in a fashion similar to when you rub your eyes and your vision starts to clear up slowly. 

Its not unique to this format, but PNG uses an algorithm called the **Adam7** pass where an interlaced image can be broken into 7 subimages where each replicates this 8 x 8 pattern across the whole image.

```
   1 6 4 6 2 6 4 6
   7 7 7 7 7 7 7 7
   5 6 5 6 5 6 5 6
   7 7 7 7 7 7 7 7
   3 6 4 6 3 6 4 6
   7 7 7 7 7 7 7 7
   5 6 5 6 5 6 5 6
   7 7 7 7 7 7 7 7
```
Then each pixel is filled in from left to right with each scan line following the order if of the number. 

:::figure
![credits to https://en.wikipedia.org/wiki/Adam7_algorithm#/media/File:Adam7_passes.gif](https://upload.wikimedia.org/wikipedia/commons/2/27/Adam7_passes.gif)

This is an example of a 16 x 16 image loaded in (animation credits to wikipedia)
:::

## Lossless compression shebangs

I think the most annoying but also interesting part of my decoder was reversing the filters that could have been applied to each scanline. In a PNG, there can be 5 kinds of filters, all contributing to the lossless compression algorithm after.

![png filter pixels](./filters.png)

| field         | which scanlines it touches to guess X | what is saved |
| ------------ | -------------------------- | ------------- |
| None         |  Itself (X) | X
| Sub          | X and pixel to its left (A) | X-A | 
| Up           | X and the pixel above it (B) | X-B |
| Avg          | X and the avg of left and above | X - floor((A+B)/2) | 
| Paeth        | Whichever is closest to A + B - C | X - paeth(A,B,C) |

With these filters, the DEFLATE algorithm consisting of 2 steps: **LZ77 and Huffman Encoding** can find patterns in the pixels that are similar to one another and compress our image in a lossless way. (More info on DEFLATE another time after I do my jpeg compression encoder with these decoded bytes).

Since the filters are always working on **original, unfiltered** pixels, we can always use the filters to find similarities to each scanline. 

:::figure
![up filter example](./up.png)

Up filter example where we notice scanline 0 and 1 are the exact same shades
:::

The DEFLATE algorithm knows that scanline 0 and 1 are exactly the same, it can pack these tokens in a smaller amount of raw bytes than before.  

## Gamma Correction

Another thing that a format like PNG has (and other formats also support) is gamma information, which describes how the stored pixel values relate to light intensity.[^1]

Because our eyes don't perceive light linearly, we're generally more sensitive to small changes in light intensity in the shadows than to equally sized changes in the highlights. Gamma encoding takes advantage of this by distributing the available pixel values according to how we perceive light.[^1]

In linear space, doubling a value doubles the light intensity. But our eyes tend to notice smaller differences in dark tones better, so using a simple power-law approximation (with an exponent < 1) allocates more values to the darker tones... 

$$
\text{Gamma encoding:}\quad V_{\text{out}} = V_{\text{in}}^{1/\gamma} 
$$

where `V_in` is the linear light intensity normalised to a range of 0 to 1, `V_out` is the encoded value, and γ isγ is typically 2.2 for displays.

:::figure
![linear and gamma distribution](./distribution.png)

Illustration of how tonal values can be redistributed (credits to wikipedia). 
:::

| Linear input | Gamma-encoded output |
|---:|---:|
| 0.0 | 0.000 |
| 0.1 | 0.351 |
| 0.2 | 0.481 |
| 0.9 | 0.953 |
| 1.0 | 1.000 |

_See how a pixel with 10% of light intensity is stored as 35.1% of the available numerical range after gamma encoding? wowowowow_

When the image is displayed, the display system compensates for this encoding by applying the correspoding display gamma to reproduce the intended linear light intensities.[^1]

But PNG is a **lossless** file format, so forcing every image to use the same gamma at encoding time could lose some of the original pixel information due to rounding and quantisation. PNG therefore expects viewers to compensate for the image's gamma at display time.[^2] An encoder can record the image gamma in an optional `gAMA` chunk, allowing the viewer to interpret the stored values appropriately.[^3]

:::tip
gamma encoding -> save image -> open image -> read gAMA -> apply gamma conversion if needed -> same same show pixel! -> tada!
:::

## to be continued... in x time

Lemme know if u have any questions! Jpeg explainer coming soon (I hope lol)!


::github{repo="beefwhale/webpepe"}


[^1]: https://www.cambridgeincolour.com/tutorials/gamma-correction.htm
[^2]: https://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html#R.Why-gamma
[^3]: https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.gAMA
