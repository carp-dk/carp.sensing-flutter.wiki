This is the wiki pages for the CACHET Research Platform (CARP) Mobile Sensing software. An overview and access to the software libraries are listed in the [main Github site](https://github.com/cph-cachet/carp.sensing-flutter).

## CARP Mobile Sensing Framework in Flutter

The CARP Mobile Sensing (CAMS) Flutter package [`carp_mobile_sensing`](https://pub.dartlang.org/packages/carp_mobile_sensing) is a programming framework for adding digital phenotyping capabilities to your mobile (health) app. CAMS is designed to collect research-quality sensor data from the smartphone on-board sensors and attached off-board wearable devices. 
These wiki pages contains an overall documentation of the main [software architecture](1.-Software-Architecture) and [domain model](2.-Domain-Model) of the framework, and how to [use](3.-Using-CARP-Mobile-Sensing) and [extend](4.-Extending-CARP-Mobile-Sensing) it, plus a set of appendices providing details on measure types, data formats, data backends, and sampling schemas.

## Available Articles

1. [Software Architecture](1.-Software-Architecture) – the overall picture.
2. [Domain Model](2.-Domain-Model) – the detailed picture of the data model(s).
3. [Using CARP Mobile Sensing](3.-Using-CARP-Mobile-Sensing) – how to use the framework in your app.
4. [Extending CARP Mobile Sensing](4.-Extending-CARP-Mobile-Sensing) – how to extends the framework, with a focus on new sensing capabilities and external (wearable) devices.
5. [Best Practice](5.-Best-Practice) – tips and trick, especially related to differences between Android and iOS.

**Appendices**

* [A - Measure Types](A.-Measure-Types)
* [B - Sampling Data Formats](B.-Sampling-Data-Formats)
* [C - Data Backends](C.-Data-Backends)
* [D - Sampling Schemas](D.-Sampling-Schemas)

## Purpose and Goals

The overall goal of CAMS is to have a programming framework that helps building custom mobile sensing applications.

The basic scenario we want to support is to allow programmers to design and implement a custom mHealth app e.g. for [cardiovascular diseases](http://www.cachet.dk/research/studies/mcardia). Such an app would have its main focus on providing application-specific functionality for cardiovascular patients. However, the goal of a mobile sensing programming framework would be to enable the programmers to add mobile sensing capabilities in a 'flexible and simple' manner. This would include adding support for collecting data like ECG, location, activity, and step counts; to format this data according to different health data formats (like Open mHealth); to use this data in the app (e.g. showing it to the user); and to upload it to a specific server, using a specific API (e.g. REST), in a specific format. 

The app should be cross-platform, i.e. available both on Android and iOS, and should be able to support different wearable devices for ECG monitoring and activity tracking. Hence, focus is on software engineering support in terms of a sound programming API and runtime execution environment, which is being maintained as the underlying mobile phone operating systems are evolving. Moreover, focus is on providing an extensible API and runtime environment, which allow for adding application-specific data sampling, wearable devices, data formatting, data management, and data uploading functionality.