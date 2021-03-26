## Capturing Devices
Capturing handwriting using GetWrite requires devices that make use of the WinTab driver / API. Generally there are two groups of devices that can be used:

1. **Digitizing tablets** are external devices that usually get connected to a host PC via USB. These kind of devices provide the most **'natural' writing situation**, as it's possible to attach a sheet of **paper** to the surface and use an **inking pen**. Though, the use of paper limits the scope of applications, i.e. the paper has to be firmly attached to the surface and if, e.g. a participant is asked to write a story, one sheet of paper may not be sufficient. Changing the paper during an ongoing experiment is not recommended. The [Wacom Intuos pen tablets](https://wacom.com/en-us/products/pen-tablets) may serve as a widely used example, but also digitizing tablets by other manufacturers may be used as long as they make use of the WinTab driver (what they usually do).

1. In **TabletPCs** the display is at the same time the writing surface. Usually, these are **smoother**, compared to paper (although it is possible to make use of special pen tips for some models), and participants have to amend their writing to these circumstances ([Gerth, et al. 2016a](http://journal.frontiersin.org/article/10.3389/fpsyg.2016.01308/full), [2016b](http://www.sciencedirect.com/science/article/pii/S0167945716300549)). The digitizers built into the TabletPCs usually have lower spatial and temporal resolution than external devices, except for [pen displays](https://wacom.com/en-us/products/pen-displays). On the other hand **all kinds of stimuli** (even moving targets) **can be shown directly on the surface/display**, and **page breaks and multiple trials are possible**. In addition, tabletPCs are often more partable. 

**March, 2021** Recent Lenovo Thinkpad devices with tablet displays use the WinTab driver and so will work with GetWrite. Microsoft Surface devices appear to have an optional WinTab driver. Please let us know your experiences.

A third kind of input device are smartpens (e.g. Anoto) and microdotted paper. These are not supported by GetWrite, however, existing data collected e.g. by [HandSpy](http://daar.up.pt/index.php/pt/handspy) can be analysed using the OpenHandWrite tool [MarkWrite](https://github.com/isolver/OpenHandWrite/wiki/MarkWrite-Walkthrough).

## Using GetWrite
There are currently three ways to collect handwriting data using GetWrite.

1. [WintabTest](https://github.com/isolver/OpenHandWrite/wiki/Running-WintabTest)
1. [Experiment Template](https://github.com/isolver/OpenHandWrite/wiki/GetWrite---Experiment-Template)
1. PsychoPy Builder example

[WintabTest](https://github.com/isolver/OpenHandWrite/wiki/Running-WintabTest) is the simplest, yet least flexible way to collect data. If you just want a fullscreen window without any stimuli and ruling you can use wintabtest right out of the box.

The [Experiment Template](https://github.com/isolver/OpenHandWrite/wiki/GetWrite---Experiment-Template) can be used as is, but is meant as a showcase of what is possible by using the template. If you want to display visual and/or auditorial stimuli and collect data, you can take the Template, alter it in your desired way and run your experiment. In the future there will also be more templates based on this. For more information see the [Experiment Template page](https://github.com/isolver/OpenHandWrite/wiki/GetWrite---Experiment-Template).

Another way to set up an experiment is to use the PsychoPy Builder. The options for creating an experiment are manyfold but also need a longer period of vocational adjustment. Detailed instructions about this tool are on our to-do-list.
