Custom reports are available within the MarkWrite GUI and can also be created for batches of files, via batchreport.py. Creating new custom reports is achieved by adding a new ReportExporter subclass to \MarkWrite\customreports.py, following the examples already there. This will require some understanding of Python and [Numpy](http://docs.scipy.org/doc/numpy-1.10.1/user/basics.html), and of the MarkWrite [pendata object](https://github.com/isolver/OpenHandWrite/wiki/PenDataSegment-Class#pendata).

**Details of currently-available reports...**
* [Detailed Segment Report](https://github.com/isolver/OpenHandWrite/wiki/Detailed-Segment-Report)
This gives a range of measures for data that have been marked up within MarkWrite (with one row per segment).