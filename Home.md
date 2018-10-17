This is the wiki pages for the CACHET Research Platform (CARP) Mobile Sensing software. 

The CARP Mobile Sensing Flutter Plugin is a digital phenotyping research platform designed to collect (via [Probes](Probes)) research-quality smartphone sensor data and attached wearable devices.It is designed to upload data to various local and remote data [Backends](Backends).
It is born together with the [CARP](https://github.com/cph-cachet/carp.documentation/wiki) backend for handling data, studies, participants, etc. and hence follows the overall CARP ontology ([domain model](Domain-Model)). 
But it is also designed to work stand-alone if you want to manage data on your own. Therefore, it comes with built-in support both for the CARP back-end, as well as for storing data locally in a file format, in the SQLlite DB, and remotely on Google Firestore cloud.

CARP Sensing Flutter is a framework and hence can be [extended](Extending-CARP-Sensing). The API documentation explains how you can e.g. create new sensing capabilities by adding your own probes (with their configuration and data formats), as well as add new data management implementation for e.g. storing data in your own data back-end.


## CARP Mobile Sensing Framework in Flutter

The following pages contains documentation for the CARP Mobile Sensing Framework in Flutter, [`carp_mobile_sensing`](https://pub.dartlang.org/packages/carp_mobile_sensing).
* [Domain model](Domain-Model)
* [Built-in Probes](Probes)
* [Extending](Extending) `carp_mobile_sensing`