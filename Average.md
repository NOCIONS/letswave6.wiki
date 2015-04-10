+ Average epochs. Average epochs across trials.
+ Sliding operation along dimension. Apply a sliding average (or other operation) along a given dimension.
+ Sliding average across trials. Apply a sliding average across trials (aka.ERP image).
+ Grand average (weighted). Compute a grand average of the signals contained in multiple datasets.
+ Linear channel map. Generate a map interpolating the values obtained at different channels along the y dimension. 
+ Pool channels. Average channels of a dataset.
+ Weighted channel average (create template). Create a template to compute a weighted channel average. 
+ Weighted channel average (apply template). Apply a weighted channel average template to one or more datasets. 

***

### Average epochs

Average epochs across trials.

![average_epochs](average_epochs.png)

* **Operation.** In addition to computing the _average_, it is also possible to compute the _median_ and the _standard deviation_ across trials.

***

### Sliding operation along dimension

Apply a sliding average (or other operation) along a given dimension (X, Y or Z).

![sliding_operation](sliding_operation.png)

This function will perform a sliding operation along a given dimension. The width of the window is defined by the window width. For each sample of the dataset along the chosen dimension, the operation will be computed using all samples within the window, centered around that sample. 

For example, if one selects to compute a sliding average along the X dimension with a window width of 0.2, the value of the output dataset at latency xi will correspond to the mean of the values obtained at xi-0.1 s and xi+0.1s  

* **Operation.** In addition to applying a sliding _average_ along a given dimension, it is also possible to compute the _standard deviation_, _maximum_, _minimum_, _75th percentile_ and _25th percentile_ along a given dimension.
* **Slide along dimension.__ The dimension along which the sliding operation should be performed.
* **Window width.** The width of the window used to compute the sliding operation.

***

### Sliding average across trials

Apply a sliding average across trials (also known as "[ERP image](http://sccn.ucsd.edu/wiki/Chapter_08:_Plotting_ERP_images)"). This can be used to compute maps expressing signal amplitude as a function of time (x-axis) and trial (y-axis). 

![sliding_average](sliding_average.png)

* **Number of lines.** The number of lines (y-axis) of the output ERPimage.
* **Use entire epoch range.** This will compute the ERPimage across the entire duration of the epochs.
* **X-axis start** and **X-axis end** define the beginning and end of the X-axis of the output ERP image. In this example, the ERPimage will be computed using the data sampled between 0 and 1.
* **Smooth using a Hanning function.** If checked, each line of the ERPimage will not correspond to the data measured at a single epoch, but to a weighted average of the data measured at that epoch and surrounding epoch. The weights are defined using a Hanning function. The width of the Hanning function is defined by the **Hanning width** field.
