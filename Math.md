+ Mathematical operations using a constant. Compute simple mathematical operations using one dataset and a constant value.
+ Mathematical operations using two datasets. Compute simple mathematical operations between two datasets.
+ Rectify or square signals
+ Threshold signals
+ Compute signal derivative

***

###Mathematical operations using a constant

Compute simple mathematical operations using one dataset and a constant value.

![math_constant](math_constant.png)

* **Operation.** The operation to perform (add, subtract, multiple, divide).
* **Constant.** The value of the constant. In this example, a constant value of 10 will be added to the signals of all datasets.

***

###Mathematical operations using two datasets

Compute simple mathematical operations between two datasets.

![math_two_datasets](math_two_datasets.png)

* **Operation.** The operation to perform (add, subtract, multiple, divide).
* **Reference dataset.** The operation will be performed on pairs of datasets, referred to as A and B. You must select one dataset as the reference dataset (B). 
* **Single epoch.** If checked, the operation will be performed using a single epoch of the reference dataset (i.e. the operation will be performed using all epochs of A and the selected epoch of B). If unchecked, the operation will be performed using all epochs of A and B (i.e. the operation will be performed using each epoch of A against each corresponding epoch of B).
* **Single channel.** If checked, the operation will be performed using a single channel of the reference dataset (i.e. the operation will be performed using all channels of A and the selected channel of B). If unchecked, the operation will be performed using all channels of A and B (i.e. the operation will be performed using each channel of A against each corresponding channel of B).
* **Single index.** If checked, the operation will be performed using a single index of the reference dataset (i.e. the operation will be performed using all indexes of A and the selected index of B). If unchecked, the operation will be performed using all indexes of A and B (i.e. the operation will be performed using each index of A against each corresponding index of B).

***



###Compute signal derivative

Compute the signal derivative. The derivative is computed by subtracting from each sample of the dataset the value measured at the preceding sample of the dataset (yi=yi-yi-1).

![derivate](derivate.png)