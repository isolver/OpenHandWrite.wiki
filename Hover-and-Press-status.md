Data are either imported into MarkWrite with a ready made status field (this is the case for GetWrite hdf5 files) or this field is created when it is read into MarkWrite (Eye & Pen tyxp files and HandSpy xml files). In the latter two cases, no hover data are available, and so the FIRST_ENTER status is only given to the first sample in the file.

Status data look like this:

```
time: 2.000 status: [HOVER, FIRST_ENTER, FIRST_HOVER]
time: 2.008 status: [HOVER]
time: 2.015 status: [PRESS, FIRST_PRESS]
time: 2.023 status: [PRESS]
time: 2.030 status: [PRESS]
time: 2.038 status: [PRESS]
time: 2.045 status: [HOVER, FIRST_HOVER]
time: 2.053 status: [HOVER]
time: 2.060 status: [HOVER]
```
* FIRST_ENTER: First pen sample reported when pen enters trackable surface / region. This marks the start of a "series".
* FIRST_HOVER: First pen sample with pressure == 0 that either: is also FIRST_ENTER sample or is in a series and the previous sample's pressure > 0.
* HOVER: Any pen sample with pressure == 0. This means the pen is within the trackable region of the digitizing surface but is not physically touching it. Not all digitizing pens provide samples with this state
* FIRST_PRESS: Pen sample with pressure > 0 that either: is also a FIRST_ENTER sample or is in a series and the previous sample's pressure == 0.
* PRESS: Any pen sample with pressure > 0. This means the pen is in physical contact with the tablet / digitizing surface.


This status information is used internally by MarkWrite to permit selection actions for runs and series. They are also available in the internal pendata array and so can be used in computing variables to be output in custom reports.

_**How is status determined in GetWrite?**_   Markwrite makes no changes to hdf5 file pen sample status/state values; they are populated at runtime and saved to the hdf5 file. FIRST_ENTER sample status state is set by iohub based on receiving a wintab WT_PROXIMITY msg. WT_PROXIMITY msg's occur when the pen first enters the detectable surface / area and when the first pen leaves the detectable surface / area. However WT_PROXIMITY events contain no position / pressure / etc. data. When a wintab WT_PROXIMITY msg is received, and the msg's lParam & 0xffff is > 0, this means the pen just entered the detectable region. iohub effectively uses this to set a flag that is consumed by the next pen sample event (wintab WT_PACKET msg) is received from the device, adding FIRST_ENTER to the state of the iohub pen sample being created. So ISI information is no longer used at all in markwrite, it is not even being computed anymore.