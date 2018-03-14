# Alternative methods

## Using "TurboReg"
* _TurboReg_ (http://bigwww.epfl.ch/thevenaz/turboreg/) is a very powerful plugin that automatically registers two images. It can be also applied to an image stack and the authors also provides us with a wrapper plugin that helps slice-to-slice alignment (_StackReg_ http://bigwww.epfl.ch/thevenaz/stackreg/). I had a situation in which I had to register the original images in reference to landmark data obtained in the images digitally processed by filters. In that case, I need to write some simple script to re-format the landmarks file exported by _TurboReg_ to re-apply it to another image stack.
1. In _TurboReg_, set the Source as the clearly resolved image stack to be aligned and the Target as a duplicated copy of a slice from the same image stack to be used as a reference. I chose one of the slices in the middle of the image stack as the reference target.
2. Check "Save on Exit" and select "Accurate".
3. Press "Batch" button to start the run.
4. Save the landmarks as "landmarks.txt".
5. Run a python script "landmark2Table.py", which flattens the "landmarks.txt" into a tab-limited text file of "LMTable.txt".
6. Import "LMTable.txt" into ImageJ as a Results Table.
7. Run an ImageJ macro "TurboRegBatchRigidBody" that repetitively calls TurboReg to transform the images with reference to the given landmarks. 
