+ [Crop signals]. Crop signals along the X/Y/Z dimension(s).
+ [Downsample signals]. Downsample signals using a user-defined integer ratio.
+ [Resample signals]. Resample signals using a user-defined samplingrate. 
+ [New channel : linear mix]. Create a new channel, based on a linear mixture of existing channels.

***

### Crop signals

Crop signals along the X, Y and/or Z dimension(s). 

![crop_signals](crop_signals.png)

* **Crop X-dimension.** Crop signals along the X-dimension. 
* **_Start._** The lower limit of the cropped signals along the X-dimension.
* **_End._**  The upper limit of the cropped signals along the X-dimension. For example, setting Start to -0.25 and End to +0.75 will generate a new dataset with epochs extending between -0.25 and +0.75 s 
* **_Size._** The number of bins (samples) in the X-dimension.
* **Crop Y-dimension.** Crop signals along the Y dimension.
* **Crop Z-dimension.** Crop signals along the Z dimension.

***

### Downsample signals

Downsample signals along the X, Y and/or Z dimension(s). 

![downsample_signals](downsample_signals.png)

* **X-dimension downsample ratio.** The integer value by which the X-dimension sampling rate should be downsampled. For example, if the samplingrate is 1000 Hz and the downsample ratio is 2, the output dataset will have a sample rate of 1000/2=500 Hz.
* **Y-dimension downsample ratio.**  If your dataset has a Y-dimension, this defines the downsample ratio for the Y dimension. Note that a downsample ratio of 1 will leave the samplingrate unchanged.
* **Z-dimension downsample ratio.**  If your dataset has a Z-dimension, this defines the downsample ratio for the Y dimension. Note that a downsample ratio of 1 will leave the samplingrate unchanged.

***

### Resample signals

Resample signals using a user-defined samplingrate. The signals will be interpolated using one of several available interpolation methods. 

![resample_signals](resample_signals.png)

* **Change X-dimension sampling rate.** If checked, the function will resample the X-dimension, such that the samplingrate of the output dataset will correspond to the value entered in the samplerate field. In this example, the dataset will be resampled to reach a sampling rate of 1000 Hz.
* **Change Y-dimension sampling rate.** This option is available if the dataset contains a Y dimension.
* **Change Z-dimension sampling rate.** This option is available if the dataset contains a Z dimension.
* **Interpolation method.** Several methods can be used for interpolation. See this [link](http://www.mathworks.com/help/vision/ug/interpolation-methods.html) for details. 
