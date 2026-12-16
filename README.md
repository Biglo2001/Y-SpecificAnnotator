# Y-SpecificAnnotator
Label LEGO images faster than using X-AnyLabelling

Does not work with .HEIC images. Supports jpeg and png.
Works for rectangle bounding boxes (they need to be created using X-AnyLabelling).

**NO AUTOSAVE** Remember to save your work!

supports these LEGO pieces:
4073, 3023, 3623, 3710, 6555
3005, 3004, 3622, 3010, 3009
3062, 3003, 3002, 3001,
3022, 3021, 3020,
54200, 2654, 6215

Tested using Chromium on a vertical HD screen.
You might need to zoom in or out if you use a horizontal screen.
Made for usage with a mouse and keyboard.

# usage
Open your folder containing your images and json files.

Drag and drop a brick from the list onto the bounding box. 
The program assigns that label to the bounding box.
At the end the json can be exported again so the image+json can be used in x-any labelling.

# example

![example](./example.png)
