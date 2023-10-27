
Hardtarget DRF is used as input to [[GMF Analysis]].

The Hardtarget DRF is an instance of the Digital_RF format, with one additional metadata file _metadata.ini_ at the top-level folder.
 


## Digital_RF Data Format

Digital_RF format is defined by the Python module [digital-rf - PyPI](https://pypi.org/project/digital-rf/). The Digital RF project encompasses a standardized HDF5 format for reading and writing of radio frequency data and the software for doing so. The format is designed to be self-documenting for data archive and to allow rapid random access for data processing.

The format describes a folder structure as the following.

```
drf
└── uhf
    ├── 2021-04-12T11-00-00
    │   ├── rf@1618228761.000.h5
    │   ├── rf@1618228762.000.h5
    │   ├── rf@1618228763.000.h5
    │   ├── rf@1618228764.000.h5
    │   ├── rf@1618228765.000.h5
    │   ├── rf@1618228766.000.h5
    │   ├── rf@1618228767.000.h5
    │   ├── rf@1618228768.000.h5
    │   ├── rf@1618228769.000.h5
    │   ├── rf@1618228770.000.h5
    │   ├── rf@1618228771.000.h5
    │   ├── rf@1618228772.000.h5
    │   ├── rf@1618228773.000.h5
    │   └── rf@1618228774.000.h5
    └── drf_properties.h5

```

The `drf.DigitalRFWriter()` call point is used as follows:
```
    rf_writer = drf.DigitalRFWriter(
        write_dirpath,  # directory
        np.complex64,  # dtype
        3600,  # subdir cadence secs
        1000,  # file candence millisecs
        t0,  # start global index
        1000000,  # sample rate numerator
        1,  # sample rate denominator
        uuid_str="uhf",
        compression_level=0,
        checksum=False,
        is_complex=True,
        num_subchannels=1,
        is_continuous=True,
        marching_periods=True,
    )
```


## Meta-data

As Digital_RF does not allow arbitrary meta information, Hardtarget DRF additionally specifies one extra file _metadata.ini_, to be store at the top level.

```
drf
├── metadata.ini
└── uhf
    ├── 2021-04-12T11-00-00
    │   ├── rf@1618228761.000.h5
    │   ├── rf@1618228762.000.h5
    │   ├── rf@1618228763.000.h5
    │   ├── rf@1618228764.000.h5
    │   ├── rf@1618228765.000.h5
    │   ├── rf@1618228766.000.h5
    │   ├── rf@1618228767.000.h5
    │   ├── rf@1618228768.000.h5
    │   ├── rf@1618228769.000.h5
    │   ├── rf@1618228770.000.h5
    │   ├── rf@1618228771.000.h5
    │   ├── rf@1618228772.000.h5
    │   ├── rf@1618228773.000.h5
    │   └── rf@1618228774.000.h5
    └── drf_properties.h5

```

Metadata file

```
[Experiment]
name = leo_bpark
version = 2.1u
sample_rate = 1000000
ipp = 20000
file_secs = 12.8
tx_pulse_length = 1920.0
doppler_sign = -1.0
round_trip_range = false
rx_channel = uhf
rx_start = 2.0
rx_end = 19997.0
tx_channel = uhf
tx_start = 82.0
tx_end = 2002.0
cal_on = 19900.0
cal_off = 19997.0
radar-frequency = 929.6
```


  * Instrument
    * Static: Lat, Lon, Height
    * Identifier for antenna description (how to extract actual antennas?; can there be multiple antennas?)

  * Mode
    * Name
    * Version

  * Channel specific information
    * Carrier Frequency
    * Sampling Interval _or_ Sampling Frequency
    * Bandwidth of signal
    * Filter type(?)

  * Acquisition
    * Absolute time of first sample

  * Pointing pattern
    * Static: azimuth and elevation
    * Multi-pointing: Sequence of
      * azimuth, elevation, dwell time, slew time
    * Tracking (Open for improvement!): sequence of instantaneous pointings, connected by constant slew rate 
      * azimuth, elevation, time


