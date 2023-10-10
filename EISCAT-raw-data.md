
# EISCAT raw data formats

[Description of format](https://eiscat.se/scientist/user-documentation/parameter-block-layout/) from [EISCAT](https://eiscat.se/).

Each run results in a directory named like `leo_bpark_2.2_SW@32m`. The first part of the name is the name and version of the mode ("experiment" in EISCAT terminology"), here it is `leo_bpark`, version 2.2.  The name is freely chosen and may reflect the intended use (here, beam-park observations of low Earth orbit -- LEO -- objects), but not necessarily. Next comes the country code for the responsible experimenter (here: "SW" for Sweden.  "CP" is for Common Programmes, observations run for all associates and billed commonly).  After the `@` comes a code which identifies the instrument. `uhf` and `vhf` refer to the mainland radars, while `32m` and `42m` denotes the two antennas of the EISCAT Svalbard Radar, or ESR.  In addition, data taken in the plasma line receiver of the ESR are labelled `32p`.

Under this level you will find directories, one per hour, named according to the format `YYYYMMDD_HH`, e.g. `20211120_02` for data taken between 02:00 and 03:00 UT on Nov. 20th, 2021. In these directories are the data files, named `ssssssss.mat`, where `ssssssss` is the number of seconds since the start of the year at the time the dump was made, to the nearest second. It will be close to the end time of the data, but not necessarily to the nearest second.

Data is recorded in Matlab (v.4) files, one file per integration period (mode dependent, but typically between 2 and 20 seconds).  The data files contain 3 or 4 matlab arrays:
 * `d_ExpInfo` [ASCII string] is the name and version of the radar mode.
 * `d_parbl` [array of 32-bit floating-point values] metadata of the radar and mode (see below)
 * `d_data` [array of 2x32-bit complex floating-point values] integrated data from the current integration period, and optionally
 * `d_raw` [array of 2x16-bit complex integer values] the raw (baseband, decimated) samples.

## Metadata `d_parbl`

(Historical note: The name of the variable comes from the "parameter block" which preceeded data on the 1/2-inch tapes that were used by EISCAT in its first decades.)

Extracting from the documentation, the following fields of the parameter block are likely to be of use:

| Entry number | Description |
| ------------ | ----------- |
| 1   | Dump end year        |
| 2   | Dump end month       |
| 3   | Dump end day         |
| 4   | Dump end hour        |
| 5   | Dump end minutes     |
| 6   | Dump end seconds     |
| 7   | Integration time, seconds         |
| 8   | Output power, W      |
| 9   | Dump end minutes     |
| 10  | Dump end seconds     |
| 11  | Dump end time, seconds  since Jan 1st, 1970  |
| 12  | Dump sequence number  |
| 21  | Noise injection calibration, K |
| 22  | pre-integration factor |
| 31-39 | rx frequency [MHz], channels  1 to 8 |
| 40  | `d_parbl` version number |
| 41  | antenna / data source ID |



