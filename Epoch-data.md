It is possible to assign user-defined variables to each epoch of the dataset. This can be, for example, a variable containing single-trial reaction times, ratings, quality of perception.

If epochs of the dataset are deleted at a later stage (for example, while performing artifact rejection), the epochdata variable will be automatically trimmed such as to keep only the data related to the remaining epochs.

The epochdata variable can also be used at a later stage to select epochs which satisfy a given condition (e.g. generate a dataset with only epochs where reaction time was <500 ms; where rating was >5, etc).

![epochdata](epochdata.png)

To add epochdata to a dataset, the variable must be loaded/created in the Matlab workspace. All variables currently present in the workspace are shown in the upper listbox. Use the **Refresh** button to update its content.

* **Load MAT file in workspace.** This opens a file dialog box, prompting you to load a MAT file in the Matlab workspace. 
* **Load CSV file in workspace.** This opens a file dialog box, prompting you to load a CSV file in the Matlab workspace.

The lower listbox displays all the fields present in the epoch data structure of the dataset.

* **Import selected variable into selected field.** The variable selected from the Matlab workspace will be stored in the currently selected epochdata field. Note that the number of elements in the selected variable **must** correspond to the number of trials. 
* **Create new (blank) field.** Create a new field in the epochdata structure.
* **Rename selected field.** Rename the currently selected field in the epochdata structure.
* **Delete selected field.** Delete the currently selected field in the epochdata structure.
