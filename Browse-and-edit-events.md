Browse and edit the events stored in a dataset. Events are used to store the latency of all the events occurring during data acquisition, such as stimulus onset.

![edit_events](edit_events.png)

* **Events.** The list of available event codes are shown in the left listbox. If you select a given event code, all occurrences will be shown in the right table, including the epoch and latency of each occurrence.
* **Event table.** You can manually edit the event codes, epoch position and latencies by changing the values in the table. However, you must click Update event list to update the events of the dataset using the data displayed in the table.
* **Add.** Add an event at the current position.
* **Delete.** Delete the currently selected event.
* **Send to workspace.** Send all events as a variable to the Matlab workspace. This makes it easy to edit events using a script, or using Excel. The variable will be a cell array, with column 1 = code, column 2 = epoch and column 3 = latency.
* **Read from workspace.** Real all events from a variable stored in the Matlab workspace. The variable must be of the format : column 1 = code, column 2 = epoch, column 3 = latency.
* **Workspace variable name.** The name of the variable in the Matlab workspace used to Send to workspace or to Read from workspace.
