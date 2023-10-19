# Welcome to the resordan wiki!

`resordan` is a package meant to do all things space debris radar analysis. This wiki describes the overall architecture and thinking behind the package and its different functionalities. 


## Use cases

* [Detections](Case-Detections): The user has raw data, and wants to identify (tentative) detections from those
* [Clustering](Case-Clustering): From a set of tentative detections, find those that belong together, and form tracklets
* [Correlations](Case-Correlations): Correlated (known objects) or uncorrelated (newly discovered objects) tracklets
* [IOD](asdf) Orbits for newly discovered objects
* [OK](asdf) Orbit updates for rediscovered objects


* [name](adsf9) Download the space track catalogue; intialize or update local catalogue


## Products

* [[EISCAT-raw-data]]
* [[GMF-In]]
* [[GMF-Out]]

## Functions

* [[eiscat2drf]]
* [[analyzegmf]]

## Repositories

* [resordan](https://github.com/danielk333/resordan)
* [SORTS](https://github.com/danielk333/SORTS) 
* [hard_target](https://github.com/jvierine/hard_target)

