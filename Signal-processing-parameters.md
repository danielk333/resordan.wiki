## Example

File type "config.ini".

```
[signal-processing]
    doppler_sign=-1.0
    round_trip_range=True
    n_ipp=5
    ipp_offset=0
    min_range_gate=3420
    max_range_gate=10000
    range_gate_step=1
    frequency_decimation=16
    clutter_length=1500
    min_acceleration=-300.0
    max_acceleration=300.0
    acceleration_resolution=0.2
    num_cohints_per_file=100
    node_GPUs=1
    ; reduce_range=False
    ; reduce_range_rate=True
    ; reduce_acceleration=True

```
## Field Descriptions

#### doppler_sign=-1.0
> WARNING - this is also in experiment parameters

#### round_trip_range=True
> WARNING - this is also in experiment parameters
> use round-trip range convention. if false, use total range and range-rate

round_trip_range=false
#### n_ipp (int)
> Number or interpulse periods to coherently integrate

#### ipp_offset (int)
> ?

#### min_range_gate (int)
> ?

#### max_range_gate (int)
> ?

#### range_gate_step (int)
> How many samples do we step in rang in the first stage of the course search.

#### frequency_decimation (int)
> How much decimation in frequency. This affects minimum and maximum allowed Doppler shift.

#### clutter_length (int)
> how many samples do we remove due to ground clutter

#### min_acceleration (float)
> minimum acceleration to search for (m/s^2)

#### max_acceleration (float)
> maximum acceleration to search for (m/s^2)

#### acceleration_resolution (float)
> how many radians of resolution do we want for the acceleration search

#### num_cohints_per_file (int)
> how many coherent integration periods do we include in one output file smaller means that lower latency can be achieved

#### reduce_range (boolean)
> ?

#### reduce_range_rate (boolean)
> ?

#### reduce_acceleration (boolean)
> ?

#### node_GPUs (int)
> ?

#### Questions
- snr_thresh: should there be a smallest signal-to-noise ratio to accept as target?

