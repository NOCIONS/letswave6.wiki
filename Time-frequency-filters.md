These functions allow applying a time-frequency filter to single-trial EEG/MEG data, as implemented in [Hu et al. (2012)](http://www.ncbi.nlm.nih.gov/pubmed/20004255).

The procedure is used to enhance the signal-to-noise ratio of single-trial ERPs, and involves the following two steps: (1) [building a time-frequency filter template](https://github.com/NOCIONS/letswave6/wiki/Time-frequency-filters#build-wavelet-filter) and (2) [applying the time-frequency filter template](https://github.com/NOCIONS/letswave6/wiki/Time-frequency-filters#applying-wavelet-filter) to single-trial data.

See also the [Single trial analysis](https://github.com/NOCIONS/letswave6/wiki/Single-trial-analysis) section.

***

### Build wavelet filter

Build a time-frequency filter using a continuous wavelet transform, as implemented in [Hu et al. (2012)](http://www.ncbi.nlm.nih.gov/pubmed/20004255).

![build_wavelet_filter](build_wavelet_filter.png)

* **Channel.** Separate time-frequency filters can be built for a selection of channels. Select one or more channels for which a time-frequency filter template should be computed. Note that applying the filter is very time consuming. Therefore, it is recommended to restrict the filter procedure to a single channel. 
* **Frequency range.** The frequency range to include in the time-frequency filter. The frequency range is defined by setting the Start frequency and End frequency (i.e. the lower and upper limits of the time-frequency transform). The number of lines of the time-frequency transform is defined by adjusting the Frequency step. Increasing the frequency step will reduce the number of frequency lines to compute and, hence, reduce computing time, but also reduce the quality of the filter. Increasing the frequency step will increase the number of frequency lines, increase computing time, but also increase the quality of the filter
* **Threshold.** The threshold used to define which bins of the time-frequency maps should be kept, and which should be rejected (considered as noise). Increasing this value will exclude more bins and, possibly, remove more noise (but may also remove some signal). Reducing this value will exclude less bins and, possibly, remove less noise (but also retain more signal). See [Hu et al. (2012)](http://www.ncbi.nlm.nih.gov/pubmed/20004255) for details.

***

### Applying wavelet filter

Apply a time-frequency filter computed using the Build Wavelet Filter function, as implemented in [Hu et al. (2012)](http://www.ncbi.nlm.nih.gov/pubmed/20004255).

![build_wavelet_filter](build_wavelet_filter.png)

* **Select wavelet filter template.** Select the dataset containing the wavelet filter template.
* **Channels.** Select the channel(s) onto which the time-frequency filter template should be applied. 
