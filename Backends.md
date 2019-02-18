The framework contain the following data managers:

* [`ConsoleDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/ConsoleDataManager-class.html) - prints data to the Dart console.
* [`FileDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/FileDataManager-class.html) - a data manager that stores data to a local file as zipped json.

## Files

The `FileDataEndPoint` allow sensing data to be stored in a JSON file on the local device. A `FileDataEndPoint` endpoint can be created and added to the study protocol, like this:

```
Study myStudy = ...

final FileDataEndPoint fileEndPoint = new FileDataEndPoint(DataEndPointType.FILE);
fileEndPoint.bufferSize = 500 * 1000;
fileEndPoint.zip = true;
fileEndPoint.encrypt = false;
myStudy.dataEndPoint = fileEndPoint;
```

Files will be stored in the directory where the application may place files that are private to the application. On iOS, this is the `NSDocumentsDirectory` and on Android, this is the `AppData` directory. CARP sensing data is store in a subfolder called `carp/data/<study_id>/`. 
Filenames are following the schema of `carp-data-yyyy-mm-dd-hh-mm-ss-ms.json`
So a CARP JSON data file would look like.

`
carp/data/<study_id>/carp-data-yyyy-mm-dd-hh-mm-ss-ms.json
`

`.zip` is added, if the JSON file is zipped.


## Firebase

A separate Flutter package for supporting [Google Firebase as a backend](https://github.com/cph-cachet/carp.sensing-flutter/tree/master/carp_firebase_backend) is available supporting upload both as files in [Storage](https://firebase.google.com/products/storage/) as well as raw JSON in [Firestore](https://firebase.google.com/products/firestore/). Full documentation is on the Github page.

## CARP

It is designed to upload data to various local and remote data backends.
It is born together with the [CARP](https://github.com/cph-cachet/carp.documentation/wiki) backend for handling data, studies, participants, etc. and hence follows the overall CARP ontology ([domain model](Domain-Model)). 
But it is also designed to work stand-alone if you want to manage data on your own. Therefore, it comes with built-in [backend](Backends) support both for the CARP backend, as well as for storing data locally in a file format, and 