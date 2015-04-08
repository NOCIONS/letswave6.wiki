Delete duplicate events in a dataset.

![delete_duplicate_events](delete_duplicate_events.png)

If you select to **Only delete duplicate events having identical latencies**, the function will only delete duplicate events that have exactly the same latency. 

If you select to **Delete duplicate events having latency differences smaller than a given a value**, the function will delete events that have the same event code, and occur close in time. The maximum latency difference is defined by the value entered in the corresponding edit box (e.g. 0.1 s). If matching events are found, the event occurring first is kept, and the event occurring last is discarded (e.g. if two events with the same event code occur respectively at 14.56 s and 14.59 s, the event occurring at 14.59 s will be discarded.
