
The GMF-In product is used as input to [[GMF Analysis]].

GMF-In may potentially created from different sources.
 * Convert from [[EISCAT raw data]] using [[eiscat2drf]] tool

## Data Format

GMF-In is a folder with DRF (Digital_RF) files. If converted from [[EISCAT raw data]], each DRF file includes raw data and meta data from one matlab file within the EISCAT data folder.

Digital_RF is defined by the Python module [digital-rf - PyPI](https://pypi.org/project/digital-rf/).
The Digital RF project encompasses a standardized HDF5 format for reading and writing of radio frequency data and the software for doing so. The format is designed to be self-documenting for data archive and to allow rapid random access for data processing.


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


