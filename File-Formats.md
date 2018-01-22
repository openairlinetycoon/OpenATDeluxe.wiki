# Graphic Data (.gli)
All graphical data is written in the .gli files.
Those files are a collection of multiple GFX files.

## File Info Header
After the main header there is information about each file. (Element info ToBeAdded)

## Image Format
Each GFX begins with a 4 byte header (ToBeAdded) then there is the pixel data. Each pixel is 2 bytes long and split up in 5 bits for red 6 bits for green and 5 bits for blue. The width and height is in the file info header.