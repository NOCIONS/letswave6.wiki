Letswave implements the following frequency and time-frequency methods : 
+ [Fast Fourier Transform (FFT)](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#fast-fourier-transform-fft)
+ [Inverse FFT](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#inverse-fft)
+ [Short-term FFT](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#short-term-fft-st-fft)
+ [Short-term FFT (as implemented in Zhang et al. 2012)](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#short-term-fft-st-fft-zhang-et-al)
+ [Continuous wavelet transform (CWT)](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#continuous-wavelet-transform-cwt)
+ [Fast CWT (as implemented in Mouraux et al. 2003)](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#fast-cwt-mouraux-et-al-2003)
+ [Hilbert transform](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#hilbert-transform)
+ [Hilbert transform and FFT across multiple frequency bands (experimental)](https://github.com/NOCIONS/letswave6/wiki/Frequency-and-time-frequency-transforms#hilbert-transform-and-fft-across-multiple-frequency-bands)

***

### Fast Fourier Transform (FFT)

Compute a discrete Fourier transform (DFT), computed with a fast Fourier transform (FFT) algorithm, as implemented in Matlab ([link](http://nl.mathworks.com/help/matlab/ref/fft.html)).

![FFT](FFT.png)

* **FFT output.** After computing the FFT, the result can be used to express the frequency spectrum of the amplitude, phase, real part, imaginary part, or complex number. 
* **Output only first half of spectrum.** If you are using the FFT to assess the amplitude or power spectrum of your signal, only the first half of the spectrum is needed, as the second half is a mirror image of the first half. Indeed, for a real signal, the FFT spectrum will be conjugate symmetric which means that the second half of the spectrum is a mirror image of the first half centred around the Nyquist frequency, (sampling rate / 2).
* **Normalize amplitudes.** The results of the FFT can be divided by N/2, where N is the length of data. This normalisation is required to match the amplitudes of the FFT spectrum with those of the original signal.

***

### Inverse FFT

Compute the inverse FFT transform. This requires a dataset with _complex_ FFT values.

![inverse_FFT](inverse_FFT.png)

* **Force the output to be real.** Due to slight rounding imprecisions, the inverse FFT of the the FFT of a real signal may, in some cases, not return real values. To ensure that the output are real values, check this option. 

***

### Short-term FFT (ST-FFT)

Compute a time-frequency transform using a short-term FFT, as implemented in Matlab.

![ST-FFT](ST-FFT.png)

* **Hanning window width (s).**  The width of the Hanning window used to compute the ST-FFT. Increasing the window width will increase the frequency resolution and decrease the temporal resolution. Decreasing the window width will decrease the frequency resolution and increase the temporal resolution.
* **Sliding step.** The default value is 1. In that case, the FFT will be computed for each bin (sample) of the time series. If you increase this value, the FFT will be computed every N bins. For example, if your time series has 1000 samples, the time-frequency map will have 1000 time samples if the sliding step = 1, and will have 500 samples if the sliding step = 2.
* **Lower frequency.** The lower frequency line to estimate.
* **Higher frequency.** The highest frequency line to estimate.
* **Number of lines.** The number of frequency lines to estimate. In this example, the time-frequency map will have 100 lines, extending between 1 and 30 Hz.
* **Postprocess.** Output the _amplitude_, _power_, _phase_, or _complex value_ of the ST-FFT.
* **Average epochs.** If you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of the average power or amplitude as a function of time and frequency, you may choose to average epochs such as to avoid storing a very large dataset containing the time-frequency maps of each single trial. Also, if you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of **phase locking values**, you should choose phase as output and choose to average epochs. 
* **Segment data relative to events.** If you are applying the CWT to a continuous EEG dataset, you can choose to segment the obtained time-frequency maps relative to the onset of a given event and, eventually, to average these epochs to obtain average time-frequency maps. The **X start** and **Y start** fields define the onset and offset of the epoch segmentation. Applying the ST-FFT to continuous data is interesting because it avoids border effects due to zero-padding. However, this will be possible if and only if your system is equipped with a large amount of memory.

***

### Short-term FFT (ST-FFT) (Zhang et al.)

Compute a time-frequency transform using the short-term FFT implemented in [Zhang et al. (2012)](http://www.ncbi.nlm.nih.gov/pubmed/22649223).

![ST-FFT_zhang](ST-FFT_zhang.png)

* **Hanning window width (s).**  The width of the Hanning window used to compute the ST-FFT. Increasing the window width will increase the frequency resolution and decrease the temporal resolution. Decreasing the window width will decrease the frequency resolution and increase the temporal resolution.
* **Lower frequency.** The lower frequency line to estimate.
* **Higher frequency.** The highest frequency line to estimate.
* **Number of lines.** The number of frequency lines to estimate. In this example, the time-frequency map will have 100 lines, extending between 1 and 30 Hz.
* **Postprocess.** Output the _amplitude_, _power_, _phase_, or _complex value_ of the ST-FFT.
* **Average epochs.** If you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of the average power or amplitude as a function of time and frequency, you may choose to average epochs such as to avoid storing a very large dataset containing the time-frequency maps of each single trial. Also, if you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of **phase locking values**, you should choose phase as output and choose to average epochs. 
* **Segment data relative to events.** If you are applying the CWT to a continuous EEG dataset, you can choose to segment the obtained time-frequency maps relative to the onset of a given event and, eventually, to average these epochs to obtain average time-frequency maps. The **X start** and **Y start** fields define the onset and offset of the epoch segmentation. Applying the ST-FFT to continuous data is interesting because it avoids border effects due to zero-padding. However, this will be possible if and only if your system is equipped with a large amount of memory.

***

### Continuous Wavelet Transform (CWT)

Compute a time-frequency transform using the Continuous Wavelet Transform as implemented in Matlab.

![CWT](CWT.png)

* **Mother wavelet short name.**  The name of the Mother wavelet. See Matlab for details. A selection of wavelet names can be chosen from the dropdown list.
* **Lower frequency.** The lowest frequency line to estimate.
* **Higher frequency.** The highest frequency line to estimate.
* **Number of lines.** The number of frequency lines to estimate. In this example, the time-frequency map will have 100 lines, extending between 1 and 30 Hz.
* **Output.** Output the _amplitude_, _power_, _phase_, or _complex value_ of the CWT.
* **Average epochs.** If you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of the average power or amplitude as a function of time and frequency, you may choose to average epochs such as to avoid storing a very large dataset containing the time-frequency maps of each single trial. Also, if you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of **phase locking values**, you should choose phase as output and choose to average epochs. 
* **Segment data relative to events.** If you are applying the CWT to a continuous EEG dataset, you can choose to segment the obtained time-frequency maps relative to the onset of a given event and, eventually, to average these epochs to obtain average time-frequency maps. The **X start** and **Y start** fields define the onset and offset of the epoch segmentation. Applying the CWT to continuous data is interesting because it avoids border effects due to zero-padding. However, this will be possible if and only if your system is equipped with a large amount of memory.

***

### Fast CWT (Mouraux et al. 2003)

Compute a time-frequency transform using the Continuous Wavelet Transform as implemented in [Mouraux et al. (2003)](http://www.ncbi.nlm.nih.gov/pubmed/12686279). The time required to compute the transform is shorter than the time required to compute the transform using the Matlab CWT.

![fast_CWT](fast_CWT.png)

* **Mother wavelet.**  The CWT can be computed using a complex Morlet wavelet, or a complex Hanning wavelet.
* **Mean frequency.** The mean frequency of the mother wavelet.
* **Spread.** The spread in time of the mother wavelet. The mean frequency and spread parameters are linked, and define the number of cycles included in the wavelet localizer. Increasing the mean frequency and/or increasing the spread will increase the overall frequency resolution but decrease the temporal resolution of the time-frequency transform. Decreasing the mean frequency and/or decreasing the spread will decrease the overall frequency resolution, but increase the overall time resolution.
* **Size.** The number of bins used to generate the Mother wavelet. It is not recommended to change this parameter, unless you understand how it may impact your results (see the RLW_fastCWT.m function.
* **Lower frequency.** The lowest frequency line to estimate.
* **Higher frequency.** The highest frequency line to estimate.
* **Number of lines.** The number of frequency lines to estimate. In this example, the time-frequency map will have 100 lines, extending between 1 and 30 Hz.
* **Postprocessing.** Output the _amplitude_, _power_, _phase_, or _complex value_ of the CWT.
* **Average epochs.** If you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of the average power or amplitude as a function of time and frequency, you may choose to average epochs such as to avoid storing a very large dataset containing the time-frequency maps of each single trial. Also, if you are applying the time-frequency transform to single trials such as to obtain a time-frequency map of **phase locking values**, you should choose phase as output and choose to average epochs. 
* **Segment data relative to events.** If you are applying the CWT to a continuous EEG dataset, you can choose to segment the obtained time-frequency maps relative to the onset of a given event and, eventually, to average these epochs to obtain average time-frequency maps. The **X start** and **Y start** fields define the onset and offset of the epoch segmentation. Applying the CWT to continuous data is interesting because it avoids border effects due to zero-padding. However, this will be possible if and only if your system is equipped with a large amount of memory.

***

### Hilbert transform

Compute the Hilbert transform, as implemented in Matlab ([link](http://nl.mathworks.com/help/signal/ref/hilbert.html)).

![hilbert](hilbert.png)

***

### Hilbert transform and FFT across multiple frequency bands

This function is still experimental, and performs the following steps : 

1. Applies an FFT bandpass filter with a given bandwidth, across the defined range of frequencies.

2. Compute the Hilbert transform for each filtered signal.

3. Compute the FFT of each transform.

The output is a 2D matrix where x-axis is frequency (FFT of the Hilbert transform) and y-axis is frequency (range of frequencies of the bandpass filters).

![hilbert_bands](hilbert_bands.png)

* **Lower frequency (Hz).** The lowest central frequency to explore.
* **Higher frequency (Hz).** The highest central frequency to explore.
* **Bandpass width (Hz).** The width of the FFT bandpass filter.
* **Frequency lines.** The number of frequency lines to compute (extending between the lower and higher frequency).
* **Transition width (Hz).** The width of the Hanning function used to compute the transition of the bandpass FFT filter.