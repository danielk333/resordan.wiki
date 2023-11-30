
## Folder format

GMF output is one folder per day, with a number of h5 files, one per `file_index`.

```
file_idx = task_idx * ipp * n_ipp * num_cohints_per_file + bounds[0]
```


```
2021-04-12T11-00-00/
└── gmf-1618228774000000.h5
```

## Data design
```
dimensions:
	accelerations = 500 ;
	integration_index = 100 ;
	range_rates = 600 ;
	ranges = 500 ;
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
  	int64 acceleration_index(integration_index, ranges) ;
  		string acceleration_index:DIMENSION_LABELS = "t", "r" ;
  		string acceleration_index:long_name = "If acceleration is reduced, contains the best acceleration index for each left over axis" ;
  	double acceleration_peak(integration_index) ;
  		string acceleration_peak:DIMENSION_LABELS = "t" ;
  		string acceleration_peak:long_name = "Acceleration at peak GMF" ;
  	int64 gmf(integration_index, ranges) ;
  		string gmf:long_name = "Generalized Matched Filter output values" ;
  		string gmf:DIMENSION_LABELS = "t", "r" ;
  	double gmf_peak(integration_index) ;
  		string gmf_peak:DIMENSION_LABELS = "t" ;
  		string gmf_peak:long_name = "Peak GMF" ;
  	int64 gmf_zero_frequency(integration_index, ranges) ;
  		string gmf_zero_frequency:DIMENSION_LABELS = "t", "r" ;
  		string gmf_zero_frequency:long_name = "Range dependant noise floor (0-frequency gmf output)" ;
  	double range_peak(integration_index) ;
  		string range_peak:DIMENSION_LABELS = "t" ;
  		string range_peak:long_name = "Range at peak GMF" ;
  	int64 range_rate_index(integration_index, ranges) ;
  		string range_rate_index:DIMENSION_LABELS = "t", "r" ;
  		string range_rate_index:long_name = "If range_rate is reduced, contains the best range rate index for each left over axis" ;
  	double range_rate_peak(integration_index) ;
  		string range_rate_peak:DIMENSION_LABELS = "t" ;
  		string range_rate_peak:long_name = "Range rate at peak GMF" ;
  	double tx_power(integration_index) ;
  		string tx_power:units = "W" ;
  		string tx_power:DIMENSION_LABELS = "t" ;
  		string tx_power:long_name = "Measured transmitted power" ;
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
  dimensions:
  	phony_dim_4 = 600 ;
  	phony_dim_5 = 500 ;
  	phony_dim_6 = 9600 ;
  variables:
  	double fvec(phony_dim_4) ;
  		string fvec:long_name = "Missing" ;
  	int rgs(phony_dim_5) ;
  		string rgs:long_name = "Missing" ;
  	int rx_window_indices(phony_dim_6) ;
  		string rx_window_indices:long_name = "Missing" ;
  } // group vector_params




```

## Metadata
Should perhaps include a sidecar metadata file with metadata from experiment and processing. 

## Data

GMF-Out is the result from [[GMF Analysis]].

GMF-Out is a HDF5 file with the following numpy arrays.

  * gmf_max
  * gmf_dc
  * r
  * a
  * v
  * tx_pwr
  * i0


