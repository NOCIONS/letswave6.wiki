Two types of filters are implemented in Letswave : 
+ Butterworth filters (bandpass, low pass, high pass, notch)
+ FFT filters (bandpass, low pass, high pass, notch)

***

### Butterworth filter

Apply a Butterworth filter to the dataset. If possible, apply the filter to your datasets before segmentation into epochs. Except for specific applications, it is recommended to use this filter for preprocessing.

![butterworth](butterworth.png)

* **Filter type.** Choose between a bandpass filter, a low pass filter, a high pass filter, or a notch filter.
* **Low cutoff frequency (Hz).** The low frequency cutoff of the filter. 
* **Low cutoff width (Hz).** The width of the low cutoff frequency. A Hanning window is used to design the cutoff transition.
* **High cutoff frequency (Hz).** The high frequency cutoff of the filter.
* **Filter order.** The order of the filter. Higher order will produce sharper filters, but may also introduce distortions in the signals.

***

### FFT filter

Apply an FFT filter to the dataset(s). 

![FFT_filter](FFT_filter.png)

* **Filter type.** Choose between a bandpass filter, a low pass filter, a high pass filter, or a notch filter.
* **Low cutoff frequency (Hz).** The low frequency cutoff of the filter. 
* **Low cutoff width (Hz).** The width of the low cutoff frequency. A Hanning window is used to design the cutoff transition.
* **High cutoff frequency (Hz).** The high frequency cutoff of the filter.
* **High cutoff width (Hz).** The width of the high cutoff frequency. A  Hanning window is used to design the cutoff transition.

In this example, we apply a bandpass filter which will remove frequencies below 0.5 Hz and frequencies above 30 Hz. The width of the transition is 0.25 Hz for the low cutoff frequency and 1 Hz for the high cutoff frequency.

![filter_example](filter_example.png)