### Supported file formats
Letswave 6 is able to export to the following two data formats : 
* [Matlab MAT files](https://github.com/NOCIONS/letswave6/wiki/Export-signals#export-datasets-to-a-matlab-mat-file)
* [ASCII text files](https://github.com/NOCIONS/letswave6/wiki/Export-signals#export-dataset-as-an-ascii-text-file)

***

### Export dataset(s) to a Matlab MAT file
Export selected dataset(s) as MAT file(s). The suffix ‘_MAT’ will be added to the filename(s).

1. Select the corresponding Import function in **File > Export**

![export_MAT](export_MAT.png)

The exported MAT file will be a matrix with all data organized according to the existing epoch/channel/index/z/y/x dimensions. Note that you may also wish to use the **Send to Workspace** button from the main interface, if you want to access the data directly from the Matlab command window.

***

### Export dataset as an ASCII text file

The exported file will be a TAB-delimited text file where different channels are stored as distinct columns, and each dataset sample is stored as a separate line. If the dataset contains multiple epochs, these will be appended one after the other.