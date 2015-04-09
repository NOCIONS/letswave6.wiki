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
