This function can be used to perform a statistical comparison of signal amplitudes and latencies measured at the event latencies in two datasets (e.g. the event latencies identifying a given ERP peak in two datasets.

![compare_events](compare_events.png)

* **Dataset A** and **Dataset B**. The datasets that should be compared.
* **Events.** The event codes that should be compared in each dataset. The latencies of the selected event codes are shown in the lower listboxes.
* **Test type.** The comparisons can be performed using a parametric test (t-test) or a non-parametric test (Wilcoxon test), for paired samples or two independent samples.  If you want to perform a paired-sample comparison, each epoch of each dataset must correspond to the same subject.
* **Compare** computes the statistical comparison.

After performing the test, the Results table can be used to display or export results. 
* **Index.** If your dataset has more than one index, you can choose which index to display.
* **Y/Z.** If your dataset includes Y- and/or Z-dimensions, you can choose which position along the Y- and Z-dimensions should be displayed.
* **Channels.** Choose one or more channels to display.
* **Plot scalp topographies.** Plot statistical scalp maps showing the results of the statistical test obtained at all scalp channels.
* **Generate table of results.** Generate a table of results. This table can then be exported into Excel or another software for further analysis.
