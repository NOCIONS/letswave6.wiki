* [Edit electrode coordinates](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#edit-electrode-coordinates). Edit electrode coordinates used to display scalp maps.
* [Edit electrode information](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#edit-electrode-coordinates). View and edit electrode information fields.
* [Edit electrode labels](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#edit-electrode-labels). Edit electrode labels.
* [Compute spline head model](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#compute-spline-head-model). Compute a 3D spline head model used to display 3D scalp maps.
* [Interpolate channel using neighbouring electrodes](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#interpolate-channel-using-the-signals-from-neighbouring-channels). If the signal collected at a given electrode is contaminated by artefacts, this function can be used to reconstruct the signal measured at that electrode using the average of the signals measured at neighbouring electrodes.
* [Flip electrodes left/right](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#flip-electrodes-leftright). Flip the signals measured at symmetric electrode locations. Signals recorded from electrodes located over the left/right hemisphere will be swapped with the signals recorded over the right/left hemisphere. This requires International 10/20 electrode labels.

***

### Edit electrode coordinates
Edit electrode coordinates (X/Y/Z). The coordinates must be read from a _chanlocs_ file.  The function will assign coordinates to all channels whose labels match the labels in the ‘chanlocs’ file. This step is required to view 2D scalp maps. For 3D scalp maps, you must also run the **Compute head model** function. 

![edit_electrode_coordinates](edit_electrode_coordinates.png)

* **Assign coordinates to channels with standard international 10/20 labels.** All channels with a label corresponding to the International 10/20 system (e.g. Cz) will be assigned a standard coordinate. 
* **Select custom file with channel locations.** Select a custom _locs_ file with channel locations and labels. All channels with a label corresponding to the label stored in the file will be assigned their corresponding coordinate.

***

### Edit electrode information
This function is used to visualize or clear electrode information (fields).

![edit_electrode_info](edit_electrode_info.png)

* **Electrodes.** The list of electrodes in the dataset.
* **Clear info.** Clear all information stored for the currently selected channels.

***

### Edit electrode labels
This function is used to edit electrode labels.

![edit_electrode_labels](edit_electrode_labels.png)

* **Old.** The original labels assigned to each channel of the dataset.
* **New.** The new labels assigned to each channel of the dataset. If the field is empty, the channel label will not be replaced.
* **Load CSV file.** Load labels from a CSV text file. 
* **Save CSV file.** Save original labels to a CSV text file. You may then use this CSV file to assign new labels, and load the new labels using Load CSV file.
* **Load LW6 header.** Load the channel labels stored in another dataset.
* **Clear.** Clear all new labels.

***

### Compute spline head model
Compute spline head model. This is required to compute 3D scalp maps. Note that computing the spline headmodel requires that you first assign electrode coordinates.

![compute_spline_headmodel](compute_spline_headmodel.png)


### Interpolate channel using the signals from neighbouring channels
This function is used to interpolate the signal collected at a given electrode location using the average of the signals recorded at surrounding electrodes. This is useful to correct recordings in which the signal recorded at a specific channel contains a large number of artifacts.

![interpolate_channels](interpolate_channels.png)

* **Channel to interpolate.** The channel that must be interpolated (i.e. whose data must be replaced by the average of the data recorded from neighbouring electrodes).
* **Channels for interpolation.** The channels that must be used to reconstruct the signal at the channel to interpolate. Usually, it is suggested to use the average of the signals measured from three surrounding electrodes.
* **Find closest electrodes.** If your dataset has channel coordinates, this function will automatically select the electrodes most closely located in space to the location of the channel to interpolate. The number of electrodes to select is defined by Number of electrodes. 

### Flip electrodes (left/right)
Flip the signals measured at symmetric electrode locations. Signals recorded from electrodes located over the left/right hemisphere will be swapped with the signals recorded over the right/left hemisphere. This requires International 10/20 electrode labels.

![flip_channels](flip_channels.png)

* **Old.** The original electrode label.
* **New.** The data contained at the original electrode label will be replaced with the data contained at the new electrode label. For example, the data recorded at channel TP8 will be replaced with the data recorded at channel TP7 (line 3), and vice-versa (line 4).
* **Auto flip.** Based on the International 10/20 electrode labels, automatically flip all lateral electrodes.