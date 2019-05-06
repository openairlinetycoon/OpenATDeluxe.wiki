# Graphic Data (.gli) from Airline Tycoon Deluxe
All graphical data is written in the gl***.gli files.
Those files are a collection of multiple GFX files.

## Main Header
1. `5 Bytes ("string") - name of the GFX file`
1. `5 Bytes of unknown value`
1. `4 Bytes (int) - Archive file size`
1. `20 Bytes of unknown value`
1. `4 Bytes (int) - GFX files in this collection (-1)`
1. `29 Bytes of unknown value`
1. `4 Bytes (int) - size of data`

## File Info Header
After the main header there is information about each file.
1. `4 Bytes (int) - Type ID of the file`
1. `1 Byte (bool)  - Is it a GFX File or something else (text etc.)`
1. `8 Bytes ("string") - Name as \n terminated string`
1. `4 Bytes (int) - The position offset of the actual file in the .gli file`

## Image Format
Each individual file has a 76 Byte long header.
1. `4 Bytes (int) - Unknown... probably the size of the header (now that I think about it....)`
1. `4 Bytes (int) - File size in bytes`
1. `4 Bytes (int) - Pixel width`
1. `4 Bytes (int) - Pixel height`

After those 76 Bytes:
Array of 16 Bytes the size of ^File size^ divided by 2 - The color array in the format of RGB565, 5 Bit Red, 6 Bit Green, 5 Bit Blue


