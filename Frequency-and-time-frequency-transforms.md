Letswave implements the following frequency and time-frequency methods : 
+ Fast Fourier Transform (FFT)
+ Inverse FFT
+ Hilbert transform
+ Short-term FFT 
+ Short-term FFT (as implemented in Zhang et al. 2012)
+ Continuous wavelet transform (CWT)
+ Fast CWT (as implemented in Mouraux et al. 2003)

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

### Hilbert transform

Compute the Hilbert transform, as implemented in Matlab ([link](http://nl.mathworks.com/help/signal/ref/hilbert.html)).

![hilbert](hilbert.png)