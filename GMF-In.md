
The GMF-In product is used as input to [[GMF Analysis]].

GMF-In may potentially created from different sources.
 * Convert from [[EISCAT raw data]] using [[eiscat2drf]] tool

## Data Format

GMF-In is a folder with DRF (Digital_RF) files. If converted from [[EISCAT raw data]], each DRF file includes raw data and meta data from one matlab file within the EISCAT data folder.

Digital_RF is defined by the Python module [digital-rf - PyPI](https://pypi.org/project/digital-rf/).
The Digital RF project encompasses a standardized HDF5 format for reading and writing of radio frequency data and the software for doing so. The format is designed to be self-documenting for data archive and to allow rapid random access for data processing.

### The `drf.DigitalRFWriter()` call point

In the legacy `eiscat2drf.py` script, we find this calling point used as follows (comments from that code):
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


