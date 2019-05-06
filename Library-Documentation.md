## GFX Library
The container of a single .gli Archive. Stores all the information about each containing file

### How to use
Create a new instance with the direct path to a .gli file
Then prepare the files with `GetFilesInLibrary()`
To get a texture from a specific file from that collection, get the desired file from the `public List<GFXFile> files` and get the returned Texture from `CreateTextureFromFile(GFXFile file)`
BEWARE - This function will currently create a new instance of `ImageTexture` each time you call that function. You will later just use the `GFXFile.Texture` (NOT IMPLEMENTED), which will cache a texture for you.