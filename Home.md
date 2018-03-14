## Drift correction using fiducial markers
### How to use (illustration using "Example.tif"):
1. Open "Example.tif" in ImageJ.
2. Select a rectangular ROI that encircles a fiducial marker or an object stationary to the stage.
* For convenience I provide "RoiSet.zip" that recorded seven rectangular ROIs encircles fiducial markers.
![Selecting the fiducial markers by rectangular ROIs](https://github.com/kxyoshida/Stage-Drift-Correction/blob/master/Example1/ExampleSelection.jpg)
3. If a Results Table is open, close it.
4. Run "fiducial Chaser" plugin (for an example, Circle radius=7.0, Max iteration=240, Final step size=0.5). This creates a Results Table showing the centre positions of the marker in two columns.
5. Changing the target marker and select another rectangular ROI to encircle the marker.
6. Run "fiducial Chaser" plugin again. This adds two columns of the centre positions of the current marker.
7. Repeat 5 and 6 several times.
8. Save the Results Table as "Results.xls".
9. Run the python script "rigidBody.py" in the same working directory. This will produce "RigidBody.txt".
10. Import "RigidBody.txt" as a Results Table.
11. Run "back2Origin RigidBody" plugin against "Example.tif".
12. We will obtain the transformed image "rb-Example.tif".
* Unfortunately the example image with the example selections do not show nice drift correction, but I hope you get the idea of how to use it. If you carefully select the ROIs or more numbers of the markers, the plugin works properly.


## Alternative methods using "TurboReg"
* _TurboReg_ (http://bigwww.epfl.ch/thevenaz/turboreg/) is a very powerful plugin that automatically registers two images. It can be also applied to an image stack and the authors also provides us with a wrapper plugin that helps slice-to-slice alignment (_StackReg_ http://bigwww.epfl.ch/thevenaz/stackreg/). I had a situation in which I had to register the original images in reference to landmark data obtained in the images digitally processed by filters. In that case, I need to write some simple script to re-format the landmarks file exported by _TurboReg_ to re-apply it to another image stack.
1. In _TurboReg_, set the Source as the clearly resolved image stack to be aligned and the Target as a duplicated copy of a slice from the same image stack to be used as a reference. I chose one of the slices in the middle of the image stack as the reference target.
2. Check "Save on Exit" and select "Accurate".
3. Press "Batch" button to start the run.
4. Save the landmarks as "landmarks.txt".
5. Run a python script "landmark2Table.py", which flattens the "landmarks.txt" into a tab-limited text file of "LMTable.txt".
6. Import "LMTable.txt" into ImageJ as a Results Table.
7. Run an ImageJ macro "TurboRegBatchRigidBody" that repetitively calls TurboReg to transform the images with reference to the given landmarks. 
* Or alternatively,
7. Run "python rigidBody.py LMTable.txt --noindex --noheader" will output "rigidBody.txt" to be used in "back2Origin_RigidBody.java"