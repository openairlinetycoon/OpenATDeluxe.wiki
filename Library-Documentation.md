## GFX Library
The container of a single .gli Archive. Stores all the information about each containing file. It is recommended to use the files in the created Images folder though.

### How to use
Create a new instance with the direct path to a .gli file
Then prepare the files with `GetFilesInLibrary()`
To get a texture from a specific file from that collection, get the desired file from the `public List<GFXFile> files` and use the `GFXFile.Texture` Property.