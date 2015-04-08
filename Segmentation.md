Segmentation functions are used to segment continuous recordings into a series of epochs of a given length.

+ Segmentation relative to events
+ Segmentation relative to events (one file per event code)
+ Segmentation relative to events (SS-EPs)
+ Segment epochs in successive chunks (SS-EPs)

***

### Segmentation relative to events

Segment a continuous dataset into a series of epochs of a given length, relative to the latencies of events.

![segmentation](segmentation.png)

* **Event codes.** Choose the event codes to include. Epochs will be segmented relative to all events having matching event codes. If you select more than one event code, the output will be a single dataset including all epochs occurring around the selected event codes. 
* **Epoch start.** The time of the first sample of each epoch, expressed relative to the event onset.
* **Epoch duration.** The duration of each epoch.
* **Epoch size.** The number of samples in each epoch. This value is dependent on the samplingrate and epoch duration.

In this example, the continuous dataset has 30 events corresponding to ‘L 1’, 30 events corresponding to ‘L 2’ and 30 events corresponding to ‘L 3’. The output dataset will thus have a total of 90 epochs (30 epochs with L_1, 30 epochs with L_2 and 30 epochs with L_3). Each epoch will have 1500 samples, extending from -0.5 s to +1 s relative to the onset of each event.

***

### Segmentation relative to events (one file per event code)

Segment a continuous dataset into a series of epochs of a given length, relative to the latencies of events. If _multiple event codes are selected, the function will generate **a separate dataset for each event code**_. 

![segmentation_2](segmentation_2.png)

* **Event codes.** Choose the event codes to include. Epochs will be segmented relative to all events having matching event codes. If you select more than one event code, the output will be multiple datasets: one dataset including all epochs occurring around each selected event code). 
* **Epoch start.** The time of the first sample of each epoch, expressed relative to the event onset.
* **Epoch duration.** The duration of each epoch.
* **Epoch size.** The number of samples in each epoch. This value is dependent on the samplingrate and epoch duration.

In this example, the continuous dataset has 30 events corresponding to ‘L 1’, 30 events corresponding to ‘L 2’ and 30 events corresponding to ‘L 3’. The output will be three datasets, each having 30 epochs. Each epoch will have 1500 samples, extending from -0.5 s to +1 s relative to the onset of each event.
