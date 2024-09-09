# Change Request to the ESA project on assessment of debris size from radar measurements

## Background

* ESA request for beam-park observations for HUSIR

* NORCE asked to add some development effort to the task list

* Looking for source of uncomfortably large discrepancies between EISCAT and NORCE detections

## Tasks from proposal

* Beam-park experiment

For this task, we will coordinate a 24-hour EISCAT observations in beam-park mode (beam pointing to the east
and elevation of 70◦) that are foreseen by ESA and NASA for the HUSIR campaign (REQ-04). The motivation
is that the LEO debris population is not static. It changes over time due to loss of particles by atmospheric drag
and re-entry and to sudden injection of particles from explosions and collisions. However, the population in certain
altitudes is now dominated by constellations. The concept of conducting regular LEO campaigns was adopted by
IADC in 2002. However, the last international campaign was conducted in 2015. Comparison of data collected
during a common collection period is needed periodically. The new campaign is scheduled to take place whiting
the two first weeks of November 2024 (REQ-05). Pencil-beam radars from NASA and ESA are contributing as well
as two phased array systems from JAXA and ISRO. The EISCAT radar systems are located at higher latitudes,
which makes EISCAT a key contributor. NORCE will prepare and submit the schedule request of observation
to EISCAT, and oversee and track its completion. The obtained data will be processed employing hard target
(General package for hard target processing of radar data in the digital rf format using matched filtering) and
resordan (Analysis routines for space objects based on observational data). The output data will be in line with
the format specified in the original contract, containing at least radar cross section (RCS), estimated size, range,
Doppler, and orbital elements (REQ-06).

* Processing pipeline validation and assessment

The RCS estimation process for the EISCAT radar systems was improved and additionally a size estimation
method was developed in the original contract. During the development and testing of the processing pipeline,
some improvements and technical debts have been identified. Thus, for this task, we will look in detail the
detection of satellites and debris of 23 Nov 2021 in order to understand why our results do not align better
with those of EISCAT hard target (REQ-01). Among the parameters to compare are signal-to-noise ratio, range,
range rate, and acceleration for the duration of the target pass through the radar beam. Jussi Markkanen, the
primary developer of EISCAT’s internal routine for hard target detection, will participate in some discussion as an
external reinforcement. Currently, hard target has equipped two GMF methods: fdpt and fgmf, and three GMF
implementations: numpy, C, and CUDA. fgmf exist in all implementations, while fdpt only in numpy. Then, this
task mission is to systematically evaluate the sensitivity of the two GMF methods (REQ-02) and compare the
performance for each of the developed GMF implementations (REQ-03). For that, it is necessary to implement
fdpt in C and CUDA as well. A couple of beam-park historical observations will be used. These data are already
in the NORCE archive. The expected observed physical parameters will be computed and estimated using hard
target with different settings. For each of those settings, we will measure the performance, in time and use of
computational resources, as well as the orbit determination quality, and detection rate. In addition, modifications
of the GMF methods will be examined to use efficiently Numba.


## Candidate task list in investigation


* Investigate potential issue with conversion from Eiscat to Hardtarget DRF. A discrepancy in time alignment has been detected between the output from old and new versions of the hardtarget convert function. The discrepancy has been detected (by Liliana) in one product. Recently processed product appears skewed by about 1300 samples (just over a ms), compared to older version. It is not known why this happens or which version is correct.  