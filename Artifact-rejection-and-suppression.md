These functions are used to identify and reject epochs contaminated by artefacts : 
+ [Reject epochs (visual inspection)](https://github.com/NOCIONS/letswave6/wiki/Artifact-rejection-and-suppression#reject-epochs-visual-inspection)
+ [Reject epochs (amplitude criterion)](https://github.com/NOCIONS/letswave6/wiki/Artifact-rejection-and-suppression#reject-epochs-amplitude-criterion)

These functions are used to suppress short-lasting artefacts such as stimulus artefacts : 
+ [Suppress artefact (based on latency)](https://github.com/NOCIONS/letswave6/wiki/Artifact-rejection-and-suppression#suppress-artefact-latency-defined)
+ [Suppress artefact (based on events)](https://github.com/NOCIONS/letswave6/wiki/Artifact-rejection-and-suppression#suppress-artefact-event-defined)

In addition, the [Interpolate channels using the signal from neighbouring channels](https://github.com/NOCIONS/letswave6/wiki/Edit-electrode-information#interpolate-channel-using-the-signals-from-neighbouring-channels) function to reconstructed a single artefacted channel. 

***

### Reject epochs (visual inspection)

This interactive GUI allows rejecting epochs based on visual inspection. 

![reject_epochs_visual](reject_epochs_visual.png)

The _upper graph_ displays all accepted epochs superimposed in green. The _lower graph_ displays all rejected epochs superimposed in red. If Average epochs is checked, instead of displaying superimposed single-trial waveforms, the graphs display the average of accepted epochs and the average of rejected epochs.

The left Epoch listbox selects a given epoch. The selected epoch is displayed as a thick black waveform in both graphs. The  Channel listbox selects the channel to be displayed in the graphs. 

* **A, R.** The **A** button defines the currently selected epochs as _Accepted_. The **R** button defines the currently selected epochs as _Rejected_. Rejected epochs appear in the _Rejected_ listbox. 
* **Find Max.** Automatically selects the epoch displaying the greatest amplitude (i.e., in most cases, the epoch most likely to contain an artifact).
* **Reset.** Clears the list of rejected epochs.
* **Amplitude criterion.** This can be used to automatically select epochs with absolute values exceeding a given amplitude criterion. The criterion will be applied to the signals measured at the selected channel. 
* **X-axis and Y-axis.** The scales of the X-axis and Y-axis can be defined manually by editing the X- and Y-axis range. It can also be adjusted automatically using the **Auto** buttons.

***

### Reject epochs (amplitude criterion)

This function is used to reject artefacted epochs based on an amplitude criterion.

![reject_epochs_amplitude](reject_epochs_amplitude.png)

* **Amplitude criterion.** The amplitude criterion. If, in a given epoch, the absolute value of the signal exceeds the amplitude criterion, the epoch will be rejected. 
* **Select channels.** When checked, rejection of epochs based on amplitude criterion will be only performed using the signals measured at the channels selected in the Channels listbox. In this example, the amplitude criterion will only be applied to the signals measured at electrode Cz.
* **X-axis limits.** When X-axis limits is checked, the amplitude criterion will only be applied to the signal measured during the defined time interval. In this example, the amplitude criterion will only be applied to the signal measured between 0 s and 1 s relative to stimulus onset.
* **Y-axis limits, Z-axis limits.** For 2D (e.g. time-frequency maps) or 3D data.

***

### Suppress artefact (latency-defined)

This function is used to suppress artifacts always occurring at the same latency (e.g. a stimulation artifact occurring at latency = 0 s).

![suppress_artifact_latency](suppress_artifact_latency.png)

The function will interpolate the values defined by the artifact limits, using the values of the signal measured just before the beginning of the artifact limit, and the signal measured just after the end of the artifact limit. 

The interpolation performed is a linear interpolation.

* **Artifact limit.** The time interval during which the artifact occurs. 

***

### Suppress artefact (event-defined)

This function is used to suppress artifacts always occurring at the same latency relative to an event in continuous data (e.g. a stimulation artifact occurring at latency = 0 s relative to a given event).

![suppress_artifact_event](suppress_artifact_event.png)

The function will interpolate the values defined by the artifact limits, using the values of the signal measured just before the beginning of the artifact limit, and the signal measured just after the end of the artifact limit. 

The interpolation performed is a linear interpolation.

* **Event code.** The code of the events defining the latency of the artefacts.
* **Artefact limit.** The time interval during which the artifact occurs. 