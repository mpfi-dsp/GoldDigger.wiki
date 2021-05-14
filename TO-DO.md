**Functionality**
* Make Output zip files save to media /OutputZip instead of to media
* Check if Pillow>=8.1.1 will work (resolve github warning)
* Add this line so that pix2pix produces consistent output (https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix/issues/636) 
* Add “try/except” statements to run.py so the user will know if there is an error
* add status field to EMImage object
* update status field in run.py functions
* display status field in unfinished runs page
* add validation to cutoff string (or change to another selection method) to ensure that only valid cutoff strings are inputted

**Readability/Documentation**
* Put docstrings on all functions and classes to describe (for python files)
* Pass classes instead of long parameter lists
* Break apart functions that are long
* Improve spacing in html files
* Remove javascript from html files and put in external file
* Create document with list of functions in each file, what they do, and description of params and output
* clean out pix2pix file (lots of old stuff)
* add errors to github error log
* Move these TO-DO items to the projects tab of github
