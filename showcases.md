# Showcases

Showcases are the informal cousins of use cases.

## List of showcases

* [name here](link) Given a raw data set, create tracklets for all catalogued objects that can be found in the data set.

## Tasks that comprise showcases

* [Data acquisition](asdf): Download the raw data and convert it to digital RF
* [Detections](Case-Detections): The user has raw data, and wants to identify (tentative) detections from those
* [Clustering](Case-Clustering): From a set of tentative detections, find those that belong together, and form tracklets
* [init](adsf) Initialize or update local catalogue from new download of the space track catalogue.
* [Correlations](Case-Correlations): Correlated (known objects) or uncorrelated (newly discovered objects) tracklets
* [IOD](asdf): Orbits for newly discovered objects
* [OD](asdf): Orbit updates for rediscovered objects
* [Object size estimation](asdf): Estimate the object size based on the detected signal to noise ratio curves