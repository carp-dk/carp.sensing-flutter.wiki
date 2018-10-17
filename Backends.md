

The framework contain the following data managers:

* [`ConsoleDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/ConsoleDataManager-class.html) - prints data to the Dart console.
* [`FileDataManager`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/FileDataManager-class.html) - a data manager that stores data to a local file as zipped json.

A file data manager with a 500 KB buffer, compression, and no encryption can be created like this:

```dart
final FileDataEndPoint fileEndPoint = new FileDataEndPoint(DataEndPointType.FILE);
fileEndPoint.bufferSize = 500 * 1000;
fileEndPoint.zip = true;
fileEndPoint.encrypt = false;
```


  