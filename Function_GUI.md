# Function_GUI Class
This class is for presenting Complex Functions/Functions on a GUI window and can be saved (and load) to file.
This Class also Implements functions.
**setters and getters and toString and other collection functions are not described in this page but excist in this class**
# Methods
## Constructors (InputOutput)
### initFromFile(String file)
Init a new collection of functions from a file
     
* @param file - the file name
     
* @throws IOException if the file does not exists of unreadable (wrong format)
### saveToFile(String file)
This Method save your collection functions to a txt file
     
* @param file - the file name
     
* @throws IOException if the file is not writable
## Drawing Methods:
### drawFunctions(int width, int height, Range rx, Range ry, int resolution)
Draws all the functions in the collection in a GUI window using the given parameters for the GUI windo and the range & resolution
     
* @param width - the width of the window - in pixels
     
* @param height - the height of the window - in pixels
     
* @param rx - the range of the horizontal axis
     
* @param ry - the range of the vertical axis
     
* @param resolution - the number of samples with in rx: the X_step = rx/resolution
### drawFunctions(String json_file)
Draws all the functions in the collection in a GUI window using the given JSON file
     
* @param json_file - the file with all the parameters for the GUI window.
     
> Note: is the file id not readable or in wrong format should use default values.