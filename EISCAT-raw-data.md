
## Data formats

[Description of format](https://eiscat.se/scientist/user-documentation/parameter-block-layout/) from [EISCAT](https://eiscat.se/).

Each run results in a directory named like `leo_bpark_2.2_SW@32m`. The first part of the name is the name and version of the mode ("experiment" in EISCAT terminology"), here it is `leo_bpark`, version 2.2.  The name is freely chosen and may reflect the intended use (here, beam-park observations of low Earth orbit -- LEO -- objects), but not necessarily. Next comes the country code for the responsible experimenter (here: "SW" for Sweden.  "CP" is for Common Programmes, observations run for all associates and billed commonly).  After the `@` comes a code which identifies the instrument. `uhf` and `vhf` refer to the mainland radars, while `32m` and `42m` denotes the two antennas of the EISCAT Svalbard Radar, or ESR.  In addition, data taken in the plasma line receiver of the ESR are labelled `32p`.

Under this level you will find directories, one per hour, named according to the format `YYYYMMDD_HH`, e.g. `20211120_02` for data taken between 02:00 and 03:00 UT on Nov. 20th, 2021. In these directories are the data files, named `ssssssss.mat`, where `ssssssss` is the number of seconds since the start of the year at the time the dump was made, to the nearest second. It will be close to the end time of the data, but not necessarily to the nearest second.

Data is recorded in Matlab (v.4) files, one file per integration period (mode dependent, but typically between 2 and 20 seconds).  The data files contain 3 or 4 matlab arrays:
 * `d_ExpInfo` [ASCII string] is the name and version of the radar mode.
 * `d_parbl` [array of 32-bit floating-point values] metadata of the radar and mode (see below)
 * `d_data` [array of 2x32-bit complex floating-point values] integrated data from the current integration period, and optionally
 * `d_raw` [array of 2x16-bit complex integer values] the raw (baseband, decimated) samples.

When getting data from the archive, the matlab files will be compressed with `bzip2`.  They can be read in Python without prior decompression by using the `bz2` standard module, and `loadmat` from `scipy.io`:

```python
In [34]: mat = loadmat(bz2.open('/data/beampark/leo_bpark_2.1u_NO@uhf/20220405_11/08164787.mat.bz2', 'rb'))

In [35]: mat
Out[35]: 
{'d_parbl': array([[ 2.02200000e+03,  4.00000000e+00,  5.00000000e+00,
          1.10000000e+01,  5.90000000e+01,  4.72030310e+01,
          1.28000000e+01,  1.68447447e+06,  7.49900000e+01,
          4.49990000e+02,  1.64915999e+09,  3.24000000e+02,
         -1.00000000e+00, -1.00000000e+00, -1.00000000e+00,
         -1.00000000e+00, -1.00000000e+00, -1.00000000e+00,
         -1.00000000e+00, -1.00000000e+00,  1.77800000e+02,
          1.00000000e+00, -1.00000000e+00, -1.00000000e+00,
         -1.00000000e+00, -1.00000000e+00, -1.00000000e+00,
         -1.00000000e+00, -1.00000000e+00, -1.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00, -1.00000000e+00,
          2.20000000e+00,  4.00000000e+00, -1.00000000e+00,
          1.64915585e+09,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          9.27200000e+02,  0.00000000e+00,  2.10000000e+00,
          0.00000000e+00,  0.00000000e+00,  0.00000000e+00,
          0.00000000e+00,  0.00000000e+00,  7.31200000e+01,
          6.40000000e+02,  9.73670000e+02,  9.69000000e+00,
          0.00000000e+00]]),
 'd_data': array([[2314783.+0.j],
        [2360103.+0.j],
        [2508924.+0.j],
        ...,
        [9729280.+0.j],
        [1993920.+0.j],
        [9581440.+0.j]], dtype=complex64),
 'd_raw': array([[   2. -50.j],
        [  64. +16.j],
        [ -70. -10.j],
        ...,
        [ -45.-147.j],
        [  58. +39.j],
        [-106. -84.j]]),
 'd_ExpInfo': array(['kst0 leo_bpark_2.1u_NO'], dtype='<U22')}
```

## Metadata `d_parbl`

(Historical note: The name of the variable comes from the "parameter block" which preceded data on the 1/2-inch tapes that were used by EISCAT in its first decades.)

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
| 9   | Elevation, degrees   |
| 10  | Azimuth, degrees     |
| 11  | Dump end time, seconds  since Jan 1st, 1970  |
| 12  | Dump sequence number  |
| 21  | Noise injection calibration, K |
| 22  | pre-integration factor |
| 31-39 | rx frequency [MHz], channels  1 to 8 |
| 40  | `d_parbl` version number |
| 41  | antenna / data source ID |

Parameter block entries 43-62 are 'user parameters'.
In the `leo` beampark experiment, these are used, and the following explanation is given:

      The following "user parameters" (upar) in d_parbl(43-62) have special meaning in the leo experiment.
           ** upar(1) contains a pricise radar controller start time in unix time format (fractional seconds since 1 Jan 1970)
              This, together with the integration time 12.8 sec, is useful in computing microsec-precise dump start time.
           ** upar(13) contains RF frequency in MHz, eg. 929.6
           ** upar(14) is a flag, if set, the RFON time is shifting as explained in 2)
           ** upar(15) contains experiment version number, e.g. 2.1


## Integrated data `d_data`

Integrated data are stored in 2x32-bit complex floating-point format, re/im pairs.  It contains all values correlated and integrated in the real-time processing as a long vector.  Depending on the mode this will be a combination of the following types of data in any quantity and in any order:
 * Power profiles: value _n_ is the sum of absolute square of sample _n_ over all pulses in the period.
 * Lag profile matrices (alternating codes): A sequence of lag profiles of lengths `N`, `N-1`, ... `N-L+1`, where `N` is the number of samples used, and `L` is the number of lags computed. Point `n` in lag profile `j` is the sum across all pulses of the products `z[n] z'[n+j]`, where the prime denotes the complex conjugate.  Decoding is performed as part of the integration process.
 * Lag profile matrices (long pulse modes): As above, but the lengths of the profiles are `N`, `N+1`, ..., `N+L-1`.
 * Other types.
The parameter block does not contain enough information to deduce the composition of the `d_data` vector, the documentation of the mode and version must be inspected to extract this information.  The available documentation can vary from mode to mode.

## Raw data `d_raw`

If present, it contains the samples as they emerged from the digital receiver, in 2x16-bit signed integer format. These have been digitally mixed to baseband and decimated to the predetermined sampling rate.  Data from different parts of the mode and different receiver channels are concatenated to one long vector of samples. As for the `d_data` vector, mode documentation must be consulted to parse this vector into its components.

### sanity check

If a mode and its processing has been correctly understood, it should be possible to recreate the `d_data` vector (to within round-off errors) from the `d_raw` samples.

## Example: `tau2_pl`

This is a fairly simple alternating code experiment, documented [here](https://eiscat.se/scientist/user-documentation/experiments-at-eiscat/tau2_pl-code/#tau2_pl.elan). The interesting bits (for our purposes) of the `d_data` vector are these:
```
# For UHF Tromso
# 0-363	364 points zero lag from channel board 1  F13 (signal)
# 364-727 364 points zero lag from channel board 1  F14 (signal)
# 334-17103 29 lags with fractionality of 3 vector length 364 channel board 1 (signal)
# 17104-17118 15 points calibration zero lag channel board 1 (signal)
# 17119-17133 15 points background zero lag channel board 1 (signal)
####
# 17134-17497 364 points zero lag background (gain) channel board 2 (gain channel)
# 17498-17512 15 points calibration zero lag channel board 2 (gain channel) 
# Ion line height coverage: lowest partial decode range gate 50 km, lowest fully decoded
# range gate 129 km, highest decoded range gate at 702 km
```
There is also some plasma line data, making a total of 34000 points in the `d_data` vector.  Some of the other files displayed on that page provide information on e.g. nco setting (actual frequencies used), the filters and decimation rates of the digital receiver, etc.




