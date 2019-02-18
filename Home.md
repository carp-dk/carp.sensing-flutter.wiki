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



CARP Sensing Flutter is a framework and hence can be [extended](Extending). The [API documentation](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/) explains how you can e.g. create new sensing capabilities by adding your own probes (with their configuration and data formats), as well as add new data management implementation for e.g. storing data in your own data back-end.

The following pages contains further documentation:

* [Domain model](Domain-Model)
* [Built-in Probes](Probes)
* [Extending](Extending) `carp_mobile_sensing`