These functions use the [STEP method](http://www.iannettilab.net/n1measure/) to estimate the latency and amplitude of ERP peaks at single-trial level. See [Hu et al. (2010)](http://www.ncbi.nlm.nih.gov/pubmed/20004255) for details. Two methods are implemented. Both methods are based on a multiple linear regression approach. 

In the [first method](https://github.com/NOCIONS/letswave6/wiki/Single-trial-analysis#multiple-linear-regression-mlr), a regressor and its temporal derivative are obtained from the across-trial average waveform. This basis set is then regressed against the corresponding time window of each single trial ERP waveform, thus yielding a latency and amplitude value for each ERP peak.

In the [second method](https://github.com/NOCIONS/letswave6/wiki/Single-trial-analysis#multiple-linear-regression-with-dispersion-term-mlrd), an additional dispersion term is added to the regression, taking into account shape distortions to estimate the single-trial latency and amplitude of ERP peaks. The method is detailed in [Hu et al. (2011)](http://www.ncbi.nlm.nih.gov/pubmed/21880936).

***

### Multiple linear regression (MLR)

Find and estimate peak latencies and amplitudes at the level of single trials. This method is detailed in [Hu et al. (2010)](http://www.ncbi.nlm.nih.gov/pubmed/20004255).

![MLR](MLR.png)

* **Select channel.** Select the channel within which the function should estimate peak latencies and amplitudes. 
* **Time interval for single-trial analysis.** The time interval to be used for the single trial analysis. This time interval should at least include the peak intervals.

The function can be used to estimate any given configuration of peaks. The Peak definition box is used to define and add peaks to the model. 
* **Peak interval.** The time interval within which the peak should occur.
* **Peak polarity.** Defines whether the peak is positive or negative.
* **Add peak.** Add the defined peak configuration to the list of peaks.
* **Clear peaks.** Delete all peak definitions.

In this example, the function will estimate two peaks using the single-trial signals measured at electrode Cz. The first peak is a negative peak whose latency must occur between 0 and 0.25 s after stimulus onset. The second is a positive peak whose latency must occur between 0.25 and 0.50 s after stimulus onset.

***

### Multiple linear regression with dispersion term (MLRd)

Find and estimate peak latencies and amplitudes at the level of single trials. As compared to the previous function, this introduces an additional ‘distortion’ parameter to account for variability in peak width across trials. The procedure is detailed in [Hu et al. (2011)](http://www.ncbi.nlm.nih.gov/pubmed/21880936).

![MLRd](MLRd.png)

* **Select channel.** Select the channel within which the function should estimate peak latencies and amplitudes. 
* **Time interval for single-trial analysis.** The time interval to be used for the single trial analysis. This time interval should at least include the peak intervals.

The function can be used to estimate any given configuration of peaks. The Peak definition box is used to define and add peaks to the model. 
* **Peak interval.** The time interval within which the peak should occur.
* **Peak polarity.** Defines whether the peak is positive or negative.
* **Add peak.** Add the defined peak configuration to the list of peaks.
* **Clear peaks.** Delete all peak definitions.

In this example, the function will estimate two peaks using the single-trial signals measured at electrode Cz. The first peak is a negative peak whose latency must occur between 0 and 0.25 s after stimulus onset. The second is a positive peak whose latency must occur between 0.25 and 0.50 s after stimulus onset.