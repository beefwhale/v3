---
title: The fun tidbits of Portable Network Graphics (PNG)
description: "A quick read on how the png stores and compresses images, lossless"
publishDate: 26 October 2026
tags:
- today I learned
draft: true
---

In october, I got curious with image compression algorithms especially after watching a computerphile video on `jpeg` compression. So this has become a pet project of mine where I use it to escape from my tutorials lol and also as a service to the failing memory of mine.

## PNG is mini cool

I recently completed my png decoder recently so I have raw pixels for my jpeg work. It was fairly straightforward with a lot of my time going to reading and writing bytes but nothing too complicated since its lossless yknow. My main source of reference was the [libpng docs](https://www.libpng.org/pub/png/pngintro.html). The fun parts of the format remains in its lossless compression filters, and interlacing.

## The basic structure

Each image is a file and files are just a series of 1s and 0s which can be represented as bytes. Each of these bytes belong in a "chunk" where each chunk indicates a piece of data. In PNG, each chunk's length is determined in it's header.

| field         | size (bytes) | usage |
| ------------ | :---: | ---------: |
| Length       | 4   |  number of bytes in chunk |
| Chunk Type | 4 | identifier for chunk type |
| Chunk data | ?? | the main shyt |
| CRC | 4 | error detection checkum for prev chunk that covers type code and data |

My decoder didn't really care for the errors (ill add it on when im less lazy) but image data mainly exists in `IDAT` chunks and the specifications of the `.png` file in `IHDR`.

### Colours and alpha channels

`IHDR` chunk contains information like the size of the image but more importantly its colour type, filter methods and interlace. Since png supports alpha channels, the parsing of bytes can differ depending on your images colour type which is important for decoders to know.

Say for example an image is a `480x480p`, we can find the byte size of each scanline by ccalculating ```Row bytes = 1 + (width * bytes per pixel)``` (1 is for the filter byte) that is at the start of every scanline.

![scanlines of an image](./scanline.png)

Bytes per pixel is calculated by bit depth and colour type affecting the way each line is parsed. Okay not that it matters to you if you're not building a decoder but imagine how these information tie together to tell how a decoder should read your image so your stuff doesnt go fucky wucky.

:::tip
bit depth = number of shades each channel can have, 8 bits is 2^8 = 256 shades per channel, 8 bit RGB = 256 * 256 * 256 = 16,777,216 colours!
:::

## How PNG sets up an incremental loading of image

Interlacing

## Lossless Compression filters
sub up average paeth

## Gamma Correction

## My favourite reads

http://gregroelofs.com/greg_main.html
http://gregroelofs.com/
