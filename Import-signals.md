### Supported file formats
Letswave 6 is able to import the following data formats : 
* Biosemi BDF
* ASALAB CNT files (ANT)
* Deltamed Coherence
* European Data Format (EDF, EDF+)
* MEGA EEG
* EEGLAB SET files
* Micromed TRC files
* Brainvision VHDR files

In addition, Letswave 6 is able to import : 
* data stored as ASCII text files
* data stored as a Matlab MAT variable
* data created using previous versions of Letswave (4,5)

***

### Import original datasets
This applies to Biosemi BDF, ASALAB CNT, Deltamed Coherence, EDF, MEGA EEG, SET, TRC and VHDR files.

1. Select the corresponding Import function in **File > Import**
![import_biosemi](import_biosemi.png)
**Select files.** Select the files you want to import.

* For **ASALAB CNT files**. If the dataset contains multiple recording blocks, the option **Split recording blocks in separate datasets** can be used to store each block as a separate dataset.

* For **Deltamed Coherence files**. In the Coherence software, you should export your data as ASCII or BIN. It is recommended to use the binary format, as this is faster and requires less space. To import the dataset, choose the text file which is created by the Coherence export function. The function will then automatically search for the associated BIN or ASCII file.

* For **MEGA EEG (Neurone software)**. Select the **folder** containing the MEGA dataset. Note that you can only import one dataset at a time. The **Session number** is used to define the number of the session to import.

***

### Import datasets created using Letswave 5

1. Select the corresponding Import function in **File > Import > Import Letswave5**
![import_LW5](import_LW5.png)
**Select files.** Select the files you want to import.

***

### Import datasets created using Letswave 4

1. Select the corresponding Import function in **File > Import > Import Letswave 4**
![import_LW4](import_LW4.png)
**Select files.** Select the files you want to import. Note that these files must have been generated using the **Export as structured MAT file** in Letswave 4.
