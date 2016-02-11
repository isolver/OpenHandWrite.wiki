## class PenDataSegment 

PenDataSegment overview......

### Attributes \ Properties

#### .name
Name of the project.

**_Returns:_** basestring

#### .pendata
Property containing the pen samples contained within the segment's time range.
Each element of the array is a single pen sample stored using
a datatype defined in `markwrite.file_io.markwrite_pendata_format`, which has
the following fields:

| Name | Description | Data Type |
|------------------|-------------|-----------|
|time| Pen sample timestamp (sec.msec format) | float64|
|x | Horizontal pen position (unit of measure varies across different input data file types) | int32|
|y | Vertical pen position (unit of measure varies across different input data file types) | int32|
|pressure | Pen pressure (0 means pen was hovering) | int16|
|state | Status flags assigned to pen sample. | uint8|
|x_filtered | Filtered horizontal pen position | float64|
|y_filtered | Filtered Vertical pen position | float64|
|pressure_filtered | Filtered Pen pressure | float64|
|x_velocity | Horizontal velocity of pen | float64|
|y_velocity | Vertical velocity of pen | float64|
|xy_velocity | Absolute 2D velocity of pen | float64|
|xy_acceleration | Acceleration of pen | float64|
|segment_id | ID of last `PenDataSegment` created that included the sample | uint16|

Since each pen sample is represented as an ndarray, pen sample fields
can be accessed using the field name or an array index.

**_Returns:_** 1D ndarray  
Each element of array is a single pen sample, using dtype `markwrite.file_io.markwrite_pendata`


#### .attribute_a  
attribute_a comments

**_Returns:_** some_return_type  
return comments....


#### .property_a  
property_a  description

**_Returns:_** some_return_type  
return comments....

***

### Methods

#### .__init__(self, *args)
Create new PenData Segment description.....

###### Arguments:
* **_name:_** basestring  
Name for the project.
* **_pendata:_** ndarray  
pendata desc.

#### .amethod(self, arg_a)
The method docstr

###### Arguments: 
- _**arg_a:**_ data_type  
arg_a comments

**_Returns:_** data_type  
return value comments


#### .bmethod(self, arg_b)
The method docstr

###### Arguments: 
- _**arg_b:**_ data_type  
arg_b comments

**_Returns:_** data_type  
return value comments


***