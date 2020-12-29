The framework contain the following data managers:

* [`ConsoleDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/ConsoleDataManager-class.html) - prints data to the Dart console.
* [`FileDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/FileDataManager-class.html) - a data manager that stores data to a local file as zipped json.
* [`carp_firebase_backend`](https://pub.dartlang.org/packages/carp_firebase_backend) supporting upload of data both as raw JSON to the Firebase database as well as (zipped) files to the Firebase Storage endpoint.
* [`carp_backend`](https://pub.dartlang.org/packages/carp_backend) supporting upload of data to the CARP backend.

## Files

The `FileDataEndPoint` allow sensing data to be stored in a JSON file on the local device. A `FileDataEndPoint` endpoint can be created and added to the study protocol, like this:

```dart
 Study study = Study("1234", "bardram",
      name: "bardram study",
      dataEndPoint: FileDataEndPoint()
        ..bufferSize = 500 * 1000
        ..zip = true
        ..encrypt = false);
```

Files will be stored in the directory where the application may place files that are private to the application. 

On iOS, this is the `NSDocumentsDirectory` and this can be accessed like accessing files on iOS via the Finder.

On Android Flutter files are stored in the `AppData` directory, which is located in the 
`data/data/<<package_name>>/app_flutter` folder. Files can be accessed via AndroidStudio.

CARP sensing data is store in a subfolder called `carp/data/<study_id>/`. 
Filenames are following the schema of `carp-data-yyyy-mm-dd-hh-mm-ss-ms.json`
So a CARP JSON data file would look like.

`
carp/data/<study_id>/carp-data-yyyy-mm-dd-hh-mm-ss-ms.json
`

`.zip` is added, if the JSON file is zipped.


## Firebase

A separate Flutter package for supporting [Google Firebase as a backend](https://github.com/cph-cachet/carp.sensing-flutter/tree/master/carp_firebase_backend) is available supporting upload both as files in [Storage](https://firebase.google.com/products/storage/) as well as raw JSON in [Firestore](https://firebase.google.com/products/firestore/). Full documentation is on the Github page.

## CARP

A separate Flutter package supports [uploading of data from the CARP Mobile Sensing Framework](https://github.com/cph-cachet/carp.sensing-flutter/tree/master/carp_backend) 
to the [CARP web service backend](https://github.com/cph-cachet/carp.webservices).
Full documentation is on the Github page.
