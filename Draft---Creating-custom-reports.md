[Use the details comments at the start of customreports.py to as the basis for some instructions here.]


So, if I create a new ReportExporter instance for a new custom report, how do I run that from within the GUI? Is doing so actually possible? This isn't essential, but it would be good.

Yes it is possible.

To create a new ReportExporter and have it available in the GUI (via File->Export->....) you need to add the ReportExporter subclass you are defining to the markwrite/customreports.py file. When markwrite starts up, it creates a menu item for each custom report defined in that file. This is where the Raw Sample Report in the Export menu is coming from.
