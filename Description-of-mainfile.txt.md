Find below the detailed list of parameters used by PSPicker and given in the ascii file `mainfile.txt`:
* `input_nordic`: nordic filename or directory name containing the nordic files to be processed. In the case of a directory, all files with extension .nor will be listed. PSPicker will loop over the nordic files listed. Please avoid to process big nordic files (> 1000 events) as all events are converted into one single structure, it’s better to cut the input files (for example it takes ~1s to store 100 events with 10 recordings into the event structure).

* `sds_path`: path to the Seicomp Data Structure (SDS) containing daily mseed files. Based on arrival times for each event, PSPicker will seek for appropriate mseed files in SDS and create one single mseed file containing all the desired traces. The mseed extraction length is specified by the parameter `extract_time`.

* `hyp`: path pointing to `HYPOCENTER` program `hyp` shipped with `SEISAN` (it’s basically where you installed `SEISAN`, but of course it can be somewhere else).

* `sfile_folder`: Directory where all output nordic files re-processed by PSPicker will be stored. There will be one single nordic file per event. Afterwards, all nordic files can be concatenated into one single “phase catalog” file (using a simple `cat *.nor` for example).

* extract_time: `[T1 T2]` array specifying the relative extraction length in seconds. The total extraction length depends on the event theoretical arrival times. Let's suppose the first absolute arrival time is `T_first` and the last, `T_last`. Then start time and end time for mseed extraction will be `T_first - T1` and `T_last + T2 `

