
We are give the task files
Lets use exiftool on the image given to us 


```
exiftool thebrochure.png    
ExifTool Version Number         : 13.55
File Name                       : thebrochure.png
Directory                       : .
File Size                       : 1154 kB
File Modification Date/Time     : 2026:07:19 07:22:20+05:30
File Access Date/Time           : 2026:12:05 21:30:01+05:30
File Inode Change Date/Time     : 2026:12:05 21:29:58+05:30
File Permissions                : -rw-rw-rw-
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 726
Image Height                    : 934
Bit Depth                       : 8
Color Type                      : RGB with Alpha
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
SRGB Rendering                  : Perceptual
Gamma                           : 2.2
Pixels Per Unit X               : 3779
Pixels Per Unit Y               : 3779
Pixel Units                     : meters
Image Size                      : 726x934
Megapixels                      : 0.678
```

No author information, comments, GPS data, or software metadata were present.

```
pngcheck -v thebrochure.png
zlib warning:  different version (expected 1.3.1, using 1.3.2)

File: thebrochure.png (1153790 bytes)
  chunk IHDR at offset 0x0000c, length 13
    726 x 934 image, 32-bit RGB+alpha, non-interlaced
  chunk sRGB at offset 0x00025, length 1
    rendering intent = perceptual
  chunk gAMA at offset 0x00032, length 4: 0.45455
  chunk pHYs at offset 0x00042, length 9: 3779x3779 pixels/meter (96 dpi)
  chunk IDAT at offset 0x00057, length 65445
    zlib: deflated, 32K window, fast compression
  chunk IDAT at offset 0x10008, length 65524
  chunk IDAT at offset 0x20008, length 65524
  chunk IDAT at offset 0x30008, length 65524
  chunk IDAT at offset 0x40008, length 65524
  chunk IDAT at offset 0x50008, length 65524
  chunk IDAT at offset 0x60008, length 65524
  chunk IDAT at offset 0x70008, length 65524
  chunk IDAT at offset 0x80008, length 65524
  chunk IDAT at offset 0x90008, length 65524
  chunk IDAT at offset 0xa0008, length 65524
  chunk IDAT at offset 0xb0008, length 65524
  chunk IDAT at offset 0xc0008, length 65524
  chunk IDAT at offset 0xd0008, length 65524
  chunk IDAT at offset 0xe0008, length 65524
  chunk IDAT at offset 0xf0008, length 65524
  chunk IDAT at offset 0x100008, length 65524
  chunk IDAT at offset 0x110008, length 39650
  chunk IEND at offset 0x119af6, length 0
No errors detected in thebrochure.png (23 chunks, 57.5% compression).

```

Only standard PNG chunks were found:

- IHDR
- sRGB
- gAMA
- pHYs
- IDAT
- IEND

There were no hidden text chunks or custom PNG chunks.

Following The Hint
The phrase "*The account behind it…*"

Lets search its social handles 

On Instagram it follows an account **@veratheconcierge**

It contained three posts which all together made up a long encoded text  

"==VEhNe1YzckBzX2FDQzB1bnRfaDRzX2IzM25fZjB1bmQhfQ===="

Lets work on this 

```
echo 'VEhNe1YzckBzX2FDQzB1bnRfaDRzX2IzM25fZjB1bmQhfQ==' | base64 -d
THM{V3r@s_aCC0unt_h4s_b33n_f0und!}  
```

Flag Found - "**THM{V3r@s_aCC0unt_h4s_b33n_f0und!}  **"

