
## Folder format

GMF output is one folder per day, with a number of h5 files, one per `file_index`.

```
file_idx = task_idx * ipp * n_ipp * num_cohints_per_file + bounds[0]
```


```
2021-04-12T11-00-00/
└── gmf-1618228774000000.h5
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


