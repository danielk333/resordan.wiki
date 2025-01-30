
Globally unique IDs have been generated as examples, below. To distinguish different types of IDs, we can add prefixes, e.g. `det-8bb32027-b621-4f1a-9f08-c3af7c75d5d8`, `obj-77d15686-5d44-4512-bf5a-b77ff5b64c97`, etc.

### Table: Detections

Every time a processing chain has accepted a clustering result as a detection, a row is added to this table. A globally unique detection ID is generated, and all instrument and processing parameters are stored with the resulting estimates.

The set of instrument parameters may be replaced with a key to a table of such parameters, as an optimization.

The set of processing parameters may be replaced with a key to a table of such parameters, as an optimization

The "estimates" field may be the whole vector of estimated target parameters, or it can be a key to a "time series" table with such vectors.

To limit the size of the table, a new table can be created periodically, e.g. once per week/month/year.


| Detection ID (unique - UUID)         | Instrument parameters | processing parameters | estimates | ... |
| :----------------------------------- | --------------------- | --------------------- | --------- | --- |
| 8bb32027-b621-4f1a-9f08-c3af7c75d5d8 |                       |                       |           |     |
| c2fa0973-ad4a-4c44-a21e-d2270aaed7f4 |                       |                       |           |     |

### Table: Objects

Every time one or more detections have been correlated to each other, or to a catalogued object, it is associated with a globally unique _Object ID_.
This table associates one object ID with any number of Detection IDs

|       Object ID (unique UUID)        | Detection ID                         | Detection ID                         | ... |
| :----------------------------------: | ------------------------------------ | ------------------------------------ | --- |
| 77d15686-5d44-4512-bf5a-b77ff5b64c97 | 8bb32027-b621-4f1a-9f08-c3af7c75d5d8 | c2fa0973-ad4a-4c44-a21e-d2270aaed7f4 |     |
|                 etc                  |                                      |                                      |     |

### (Maybe) Table: Aliases
If, after the initial correlation, several object IDs are found to be the same object, we can either rewrite the corresponding rows in the "Objects" table, or we can create a table with aliases, where the canonical object ID can be looked up from its aliases, and _vice versa_.

| Canonical ID | Alias | Alias | Alias |
| :----------- | :---- | :---- | ----- |
|              |       |       |       |

### Table: Size and shape estimates

| Object ID | estimation parameters/settings | size | shape | params ... | Detection ID vector |
| :-------- | ------------------------------ | ---- | ----- | ---------- | ------------------- |
|           |                                |      |       |            | nn, mm, xx, ...     |
|           |                                |      |       |            |                     |


### Table: Catalogues

Whenever an object is associated with an entry in a catalogue, this table connects the (internal, globally unique, canonical) object ID to the identity number of that object in the various catalogues.

| Object ID                            | NORAD ID | DISCOS ID | EUSST ID |
| :----------------------------------- | :------- | --------- | -------- |
| 77d15686-5d44-4512-bf5a-b77ff5b64c97 | 231256   |           |          |
| etc.                                 |          |           |          |
|                                      |          |           |          |

## Access patterns

### All detections in a given period

 * From the "Detections" table, select all rows that match the search date critera
 * From the table "Objects", select all rows that contain at least one of the selected detections
 * From the table "Catalogues", select the rows for all objects found
 * From the table "Size and shape estimates", select the rows for all objects found.

### Find all detections of a given object

This is the access pattern when we want to make a new shape/size estimate for a given object.

+ (If starting from externally labelled object), use the "Catalogues" table to find the internal object ID from the ID of the object in the external catalogue
+ (If using aliases): From the "Aliases" table, look up all alias Object IDs for the given object
+ From the "Objects" table, look up all detection IDs for the object (and its aliases)
+ Look up all these in the "Detections" table


## Optional Tables

### Radar mode parameters
To avoid repeating all radar mode parameters in every single detection -- potentially across hundreds of hours of data and thousands of detections -- all relevant mode parameters are collected in a single row of this table, and a key to the table is included in every detection.

| radar mode parameters ID | instrument code | mode name | phase code type | Carrier frequency | sampling rate | range to first sample | number of samples | ... |
| :----------------------- | --------------- | --------- | --------------- | ----------------- | ------------- | --------------------- | ----------------- | --- |
| uuid                     | EISCAT_UHF_TRO  | leo_bpark | random          | 927.0 MHz         | 1.0 MHz       | 2000 us               | 16000             |     |
| uuid                     | EISCAT_ESR_32m  | leo_sat   | random          | 500.8 MHz         | 1.0 MHz       |                       |                   |     |

## Hardtarget processing parameters
Similarly, each detection was made using a set of configurable processing parameters. The same raw data can be processed several times with different parameters, and the same parameters can be used across a multitude of data acquisitions, so it makes sense to collect the complete set as a row in a table. The fields here are a starting point, add as many as necessary

| hardtarget processing parameter set ID | analysis routine | number of coherent integrations | range to first gate (us/m) | range gate separation (us/m) | number of range gates | velocity gates | radial acceleration gates | thresholds |
| :------------------------------------- | ---------------- | ------------------------------- | -------------------------- | ---------------------------- | --------------------- | -------------- | ------------------------- | ---------- |
| uuid                                   | "FGMP"           | 10                              | 330 km                     | 150 m                        | 2000                  | TBD            | TBD                       | TBD        |
|                                        |                  |                                 |                            |                              |                       |                |                           |            |
## Clustering parameters
Detections are picked from GMF outputs in a clustering step, which also has a number of configurable parameters

| Clustering parameter set ID | weights | thresholds | fields |
| :-------------------------- | ------- | ---------- | ------ |
| uuid                        | ??      | ??         | ??     |
