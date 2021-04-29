**1.07**
* Users can add new folders to a queue while images in a previous folder are being run.
* Output preview is now the cropped version of the original image with area labels.

**1.06**
* Replaced preview image on Previous Runs tab and preview.png in output zip file with a PNG of the original image with area labels (to match GDTerminal). 
* Added new test models balanced and greenonly. These will be replaced.

**1.05**
* Added "03/25/2021 Experimental GoldDigger" model to model dropdown (currently not functional due to incompatible checkpoints, will be replaced soon).
* Added docstrings for some functions.

**1.04**
* Users can no longer select folders from the local mask dropdown. This is because the local mask dropdown should only be used when uploading a single image (not inside a folder).
* Removed some old comments.
* Broke up some large functions.

**1.03**
* Added threshold sensitivity parameter.
* Include model name in output files.