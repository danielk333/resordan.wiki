**Description**

GMF analysis processes a time series of radar measurements and outputs peaks in the data corresponding to detected objects passing by the radar beam. Optionally, field data included in result.

**Module**
* repository: hard-target
* module: hardtarget.gmf
* cli: 

**Parameters**

* folder: [[GMF In]]
* range - time range - restriction on range implicit in input file
* tx - transmit channel : default "uhf"
* rx - receive channel : default "uhf"
 
**Options**

* radar-experiment
* signal-processing

**Output** 
* file: [[GMF Out]]
