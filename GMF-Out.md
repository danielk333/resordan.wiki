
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
// DIMENSIONS

integration_index = 100 ;
ranges = 500 ;
range_rates = 600 ;
accelerations = 500 ;

// CONSTANT - SCALAR
double epoch_unix ;
	string epoch_unix:long_name = "Epoch of first integration in unix time" ;
	string epoch_unix:units = "s" ;


// VARIABLES - CONSTANT

double ranges(ranges) ;
	string ranges:long_name = "Matched filter ranges" ;
	string ranges:units = "m" ;

double range_rates(range_rates) ;
	string range_rates:long_name = "Matched filter range rates" ;
	string range_rates:units = "m/s" ;

double accelerations(accelerations) ;
	string accelerations:long_name = "Matched filter range accelerations" ;
	string accelerations:units = "m/s^2" ;


// VARIABLES - TIME-DEPENDENT 


int64 integration_index(integration_index) ;
	string integration_index:long_name = "Integration index within this file relative the epoch" ;

float tx_power(integration_index) ;
	string tx_power:long_name = "Measured transmitted power" ;
	string tx_power:units = "W" ;

int range_index(integration_index, ranges) ;
	string range_index:long_name = "If range is reduced, contains the best range index for each left over axis" ;

	- DROP range_index because we do not reduce over range


int range_rate_index(integration_index, ranges) ;
	string range_rate_index:long_name = "If range rate is reduced, contains the best range rate index for each left over axis" ;

int acceleration_index(integration_index, ranges) ;
	string acceleration_index:long_name = "If acceleration is reduced, contains the best acceleration index for each left over axis" ;

float gmf(integration_index, ranges) ;
	string gmf:long_name = "Generalized Matched Filter output values" ;

float gmf_zero_frequency(integration_index, ranges) ;
	string gmf_zero_frequency:long_name = "Range dependant noise floor (0-frequency gmf output)" ;


// DROP

double range_peak(integration_index) ;
	string range_peak:long_name = "Range at peak GMF" ;
	string range_peak:units = "m" ;

double range_rate_peak(integration_index) ;
	string range_rate_peak:long_name = "Range rate at peak GMF" ;
	string range_rate_peak:units = "m/s" ;

double acceleration_peak(integration_index) ;
	string acceleration_peak:long_name = "Acceleration at peak GMF" ;
	string acceleration_peak:units = "m/s^2" ;

float gmf_peak(integration_index) ;
	string gmf_peak:long_name = "Peak GMF" ;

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


