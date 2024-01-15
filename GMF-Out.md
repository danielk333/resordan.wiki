
## Folder format

GMF output is one folder per day, with a number of h5 files, one per `file_index`.

```
file_idx = task_idx * ipp * n_ipp * num_cohints_per_file + bounds[0]
```


```
2021-04-12T11-00-00/
└── gmf-1618228774000000.h5
```

## Datasets

#### gmf
> Generalized Matched Filter output values

- path : ["gmf"]
- dims : (integration_index, ranges)
- dtype : float32
- unit : ? 
- values: min/mean/max (20K, 34K, 100K)


#### gmf_zero_frequency
> "Range dependant noise floor (0-frequency gmf output)"

- path : ["gmf_zero_frequency"]
- dims : (integration_index, ranges)
- dtype : float32
- unit : ? 
- values: ?

#### range_rate_index
> If range_rate is reduced, contains the best range rate index for each left over axis"

- path : ["range_rate_index"]
- dims : (integration_index, ranges)
- dtype : int32
- unit : ? 
- values: ?

#### acceleration_index
> If acceleration is reduced, contains the best acceleration index for each left over axis

- path : ["acceleration_index"]
- dims : (integration_index, ranges)
- dtype : int32
- unit : ? 
- values: ?

#### tx_power
> Measured transmitted power

- path : ["tx_power"]
- dims : (integration_index,)
- dtype : float32
- unit : W 
- values: ?

#### range_peak
> Range at peak GMF

- path : ["range_peak"]
- dims : (integration_index,)
- dtype : float64
- unit : ?
- values: ?

#### range_rate_peak
> Range rate at peak GMF

- path : ["range_rate_peak"]
- dims : (integration_index,)
- dtype : float64
- unit : ?
- values: ?

#### acceleration_peak
> Acceleration at peak GMF

- path : ["acceleration_peak"]
- dims : (integration_index,)
- dtype : float64
- unit : ?
- values: ?


#### gmf_peak
> Peak GMF

- path : ["gmf_peak"]
- dims : (integration_index,)
- dtype : float32
- unit : ?
- values: ?


#### rgs
> ?

- path : ["vector_params"]["rgs"]
- dims : (ranges,)
- dtype : int32
- unit : ?
- values: ?

#### fvec
> ?

- path : ["vector_params"]["fvec"]
- dims : (ranges,)
- dtype : float64
- unit : Hz
- values: ?


#### acceleration_phasors
> ?

- path : ["vector_params"]["acceleration_phasors"]
- dims : (accelerations, range_rates,)
- dtype : complex64
- unit : rad
- values: ?


#### rx_stencil
> ?

- path : ["vector_params"]["rx_stencil"]
- dims : (sample_numbers,)
- dtype : bool
- unit : ?
- values: ?


#### tx_stencil
> ?

- path : ["vector_params"]["tx_stencil"]
- dims : (sample_numbers,)
- dtype : bool
- unit : ?
- values: ?

#### rx_window_indices
> ?

- path : ["vector_params"]["rx_window_indices"]
- dims : (rx_window_index,)
- dtype : int32
- unit : ?
- values: ?



## Sizes

- SAMPLE_SIZE = `(n_ipp + ipp_offset) * ipp * 1e-6 * sample_rate
- INTEGRATION_SIZE = `num_cohints_per_file`
- RANGES_SIZE = `len(np.arange(min_range_gate, max_range_gate, range_gate_step))`
- RANGE_RATES_SIZE = `function of (tx_start, tx_end, n_ipp, frequency_decimation)`
- ACCELERATIONS_SIZE = its complicated
- RX_WINDOW_SIZE = its complicated

Parameters from [[radar-experiment-parameters]] 
- ipp, sample rate, tx_start, tx_end

Parameters from [[signal-processing-parameters]]
- n_ipp, ipp_offset, num_cohints_per_file, 
- min_range_gate, max_range_gate, range_gate_step


## Dimensions

#### Sample Numbers
> Sample numbers

- path : ["sample_numbers"]
- shape : (SAMPLE_SIZE,)
- dtype : int64
- unit : no unit
- values : [0,1,...,SAMPLE_SIZE-1]

#### Integration Index
> Integration index within this file relative the epoch

- path : ["integration_index"]
- shape : (INTEGRATION_SIZE,)
- dtype : int64
- unit : no unit
- values : [0,1,...,INTEGRATION_SIZE-1]

#### Ranges
> Matched filter ranges.
> 
> Monostatic: distance (transmitter, object)
>
> Bistatic :  distance (transmitter, object) + (object, receiver)

- path : ["ranges"]
- shape : (RANGES_SIZE,)
- dtype : float64
- unit : meter (m)
- values : array([1025290.20636 , 1025589.998818, 1025889.791276, ..., 2997025.202626, 2997324.995084, 2997624.787542])

#### Range Rates
> Matched filter range rates.

- path : ["ranges_rates"]
- shape : (RANGE_RATE_SIZE,)
- dtype : float64
- unit : meter/second (m/s)
- values : [-0.0, -33.5, ... , -10044.0, 10078.0, ... 33.6]

#### Accelerations
> "Matched filter range accelerations"

- path : ["accelerations"]
- shape : (ACCELERATIONS_SIZE,)
- dtype : float64
- unit : meter/second/second (m/s/s)
- values : [-300, ... , 0.0, ..., 300]

#### RX Window Index
> RX window index

- path : ["rx_window_index"]
- shape : (RX_WINDOW_SIZE,)
- dtype : int64
- unit : no unit
- values : [0,1,...,RX_WINDOW_SIZE-1]






## H5 Data Design
```
dimensions:
	accelerations = 135 ;
	integration_index = 100 ;
	range_rates = 600 ;
	ranges = 500 ;
	rx_window_index = 9600 ;
	sample_numbers = 100000 ;
variables:
	double accelerations(accelerations) ;
		string accelerations:long_name = "Matched filter range accelerations" ;
		string accelerations:units = "m/s^2" ;
	int64 epoch_unix ;
	int64 integration_index(integration_index) ;
		string integration_index:long_name = "Integration index within this file relative the epoch" ;
	double range_rates(range_rates) ;
		string range_rates:long_name = "Matched filter range rates" ;
		string range_rates:units = "m/s" ;
	double ranges(ranges) ;
		string ranges:long_name = "Matched filter ranges" ;
		string ranges:units = "m" ;
	int64 rx_window_index(rx_window_index) ;
		string rx_window_index:long_name = "RX window index index" ;
	int64 sample_numbers(sample_numbers) ;
		string sample_numbers:long_name = "Sample numbers." ;

group: experiment {
  variables:
  	double cal_off ;
  	double cal_on ;
  	double doppler_sign ;
  	double file_secs ;
  	int64 ipp ;
  	string name ;
  	double radar_frequency ;
  	string rx_channel ;
  	double rx_end ;
  	double rx_start ;
  	int64 sample_rate ;
  	string tx_channel ;
  	double tx_end ;
  	double tx_pulse_length ;
  	double tx_start ;
  	string version ;
  } // group experiment

group: gmf {
  variables:
  	int acceleration_index(integration_index, ranges) ;
  		string acceleration_index:DIMENSION_LABELS = "t", "r" ;
  		string acceleration_index:long_name = "If acceleration is reduced, contains the best acceleration index for each left over axis" ;
  	double acceleration_peak(integration_index) ;
  		string acceleration_peak:DIMENSION_LABELS = "t" ;
  		string acceleration_peak:long_name = "Acceleration at peak GMF" ;
  	float gmf(integration_index, ranges) ;
  		string gmf:long_name = "Generalized Matched Filter output values" ;
  		string gmf:DIMENSION_LABELS = "t", "r" ;
  	float gmf_peak(integration_index) ;
  		string gmf_peak:DIMENSION_LABELS = "t" ;
  		string gmf_peak:long_name = "Peak GMF" ;
  	float gmf_zero_frequency(integration_index, ranges) ;
  		string gmf_zero_frequency:DIMENSION_LABELS = "t", "r" ;
  		string gmf_zero_frequency:long_name = "Range dependant noise floor (0-frequency gmf output)" ;
  	double range_peak(integration_index) ;
  		string range_peak:DIMENSION_LABELS = "t" ;
  		string range_peak:long_name = "Range at peak GMF" ;
  	int range_rate_index(integration_index, ranges) ;
  		string range_rate_index:DIMENSION_LABELS = "t", "r" ;
  		string range_rate_index:long_name = "If range_rate is reduced, contains the best range rate index for each left over axis" ;
  	double range_rate_peak(integration_index) ;
  		string range_rate_peak:DIMENSION_LABELS = "t" ;
  		string range_rate_peak:long_name = "Range rate at peak GMF" ;
  	float tx_power(integration_index) ;
  		string tx_power:DIMENSION_LABELS = "t" ;
  		string tx_power:long_name = "Measured transmitted power" ;
  		string tx_power:units = "W" ;
  } // group gmf

group: processing {
  variables:
  	double acceleration_resolution ;
  	int64 clutter_length ;
  	double doppler_sign ;
  	int64 frequency_decimation ;
  	string gmflib ;
  	int64 ipp_offset ;
  	double max_acceleration ;
  	int64 max_range_gate ;
  	double min_acceleration ;
  	int64 min_range_gate ;
  	int64 n_ipp ;
  	int64 node_GPUs ;
  	string node_gpus ;
  	int64 num_cohints_per_file ;
  	int64 range_gate_step ;
  } // group processing

group: vector_params {
  variables:
  	double fvec(range_rates) ;
  		string fvec:DIMENSION_LABELS = "v" ;
  		string fvec:long_name = "Missing" ;
  		string fvec:units = "Hz" ;
  	int rgs(ranges) ;
  		string rgs:DIMENSION_LABELS = "r" ;
  		string rgs:long_name = "Missing" ;
  	int rx_window_indices(rx_window_index) ;
  		string rx_window_indices:DIMENSION_LABELS = "rx_idx" ;
  		string rx_window_indices:long_name = "Missing" ;
  } // group vector_params
}

```
