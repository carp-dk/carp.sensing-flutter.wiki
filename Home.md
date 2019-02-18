This is the wiki pages for the CACHET Research Platform (CARP) Mobile Sensing software. An overview and access to the software libraries are listed in the [main Github site](https://github.com/cph-cachet/carp.sensing-flutter).

## CARP Mobile Sensing Framework in Flutter

The CARP Mobile Sensing Flutter Plugin [`carp_mobile_sensing`](https://pub.dartlang.org/packages/carp_mobile_sensing) is a digital phenotyping research platform designed to collect research-quality smartphone sensor data and attached wearable devices. 
These wiki pages contains an overall documentation of the main software architecture and domain model of the framework, and how to use and extend it.

## Table of Content

[1. Software Architecture and Domain Model]()
[2. Using CARP Mobile Sensing]()
[3. Extending CARP Mobile Sensing]()
[4. Available Sampling Packages]()
[]()


It is designed to upload data to various local and remote data backends.
It is born together with the [CARP](https://github.com/cph-cachet/carp.documentation/wiki) backend for handling data, studies, participants, etc. and hence follows the overall CARP ontology ([domain model](Domain-Model)). 
But it is also designed to work stand-alone if you want to manage data on your own. Therefore, it comes with built-in [backend](Backends) support both for the CARP backend, as well as for storing data locally in a file format, and remotely on [Google Firebase](https://github.com/cph-cachet/carp.sensing-flutter/tree/master/carp_firebase_backend) both as files in [Storage](https://firebase.google.com/products/storage/) as well as raw JSON in [Firestore](https://firebase.google.com/products/firestore/).

CARP Sensing Flutter is a framework and hence can be [extended](Extending). The [API documentation](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/) explains how you can e.g. create new sensing capabilities by adding your own probes (with their configuration and data formats), as well as add new data management implementation for e.g. storing data in your own data back-end.

The following pages contains further documentation:

* [Domain model](Domain-Model)
* [Built-in Probes](Probes)
* [Extending](Extending) `carp_mobile_sensing`