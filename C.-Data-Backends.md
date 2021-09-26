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

CARP sensing data is store in a subfolder called 

`<local_application_path>/carp/deployments/<study_deployment_id>/data`

where `local_application_path` is the folder where an application can place files that are private to the application.

* On iOS, this is the `NSDocumentsDirectory` and this can be accessed like accessing files on iOS via the Finder.

* On Android, Flutter files are stored in the `AppData` directory, which is located in the 
`data/data/<<package_name>>/app_flutter` folder. Files can be accessed via AndroidStudio.

Data files are following the schema of `carp-data-yyyy-mm-dd-hh-mm-ss-ms.json`. 
`.zip` is added, if the JSON file is zipped.


## Firebase

The [`carp_firebase_backend`](https://pub.dev/packages/carp_firebase_backend) package is a separate Flutter package for supporting [Google Firebase](https://firebase.google.com) as a backend. 
It supports uploading of data both as files in [Storage](https://firebase.google.com/products/storage/) as well as raw JSON in [Firestore](https://firebase.google.com/products/firestore/). Full documentation is provided as part of the plugin.

## CARP

The [`carp_backend`](https://pub.dev/packages/carp_backend) package is a separate Flutter package supporting the [CARP backend](https://carp.cachet.dk). It supports:
 * download of a study configuration from CARP
 * upload of data from CAMS to CARP
 * upload of custom study configurations to CARP

Full documentation is provided as part of the plugin.
