The [`carp_mobile_sensing`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/) library makes use of a set of core [`domain`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain/domain-library.html) concepts which can be related to setting up a `Study`, collecting `Datum`s via `Probe`s and handing it over to a `DataBackend`.

## Configuration of a Study - `Study`, `Task`, `Measure`

Data collection is configures as a `Study`. A `Study` holds a set of `Task`s which again hold a set of `Measure`s.

`  Study---*Task---*Meassure`
    
A `Study` can be fetched via a `StudyManager`. At the time of writing, no study managers have been implemented, so you should create your own study 'by hand' (or create your own study manager).

There are two types of tasks; the `SequentialTask` which takes all its measures in sequence, and `ParallelTask`, which starts immediately and runs all measures in parallel. Note that most measures are done either periodically (i.e. on a regular basis) or as listeners to the underlying sensors. Hence, most measures run infinitely and in parallel. 

The `Measure` specify what to measure. This done by specifying the `MeasureType` of the `Measure`. For example, the following would create two measure; one (`mLco`) for sampling location data based on event from the underlying location API on the phone, and one (`mBT`) that scans for bluetooth devices every 10 minutes using a scanning window of 2 seconds. 

````dart
  Measure mLoc = Measure(MeasureType(NameSpace.CARP, DataType.LOCATION));

  Measure mBT = PeriodicMeasure(MeasureType(NameSpace.CARP, DataType.BLUETOOTH))
    ..enabled = true
    ..frequency = 10 * 60 * 1000
    ..duration = 2 * 1000;
````

Most measures are of either of type `Measure` or `PeriodicMeasure`. However, a few specialised measures exists (like `WeatherMeasure`). You can create your own measures as part of [extending the framework](Extending).

Now that we know to configure a measure, we're ready to create the study - which basically just is a list of tasks with a list of measures. An example of creating a `Study` is shown here:

````dart
  // create the study - id and user id are required
  Study study = Study('DF#4dD', 'user@cachet.dk',
      name: 'A outdoor activity study',
      dataEndPoint: FileDataEndPoint()
        ..bufferSize = 500 * 1000
        ..zip = true
        ..encrypt = false)

  // add a task that collect location, activity and weather information
  study.addTask(SequentialTask('Sample Activity with Weather Task')
    ..addMeasure(Measure(MeasureType(NameSpace.CARP, DataType.LOCATION)))
    ..addMeasure(Measure(MeasureType(NameSpace.CARP, DataType.ACTIVITY)))
    ..addMeasure(WeatherMeasure(MeasureType(NameSpace.CARP, DataType.WEATHER))));

  // add sensor collection from accelerometer and gyroscope (careful - these generate a lot of data!)
  study.addTask(ParallelTask('Sensor Task')
    ..addMeasure(PeriodicMeasure(MeasureType(NameSpace.CARP, DataType.ACCELEROMETER),
        frequency: 10 * 1000, // sample every 10 secs
        duration: 10 // for 10 ms
        ))
    ..addMeasure(PeriodicMeasure(MeasureType(NameSpace.CARP, DataType.GYROSCOPE),
        frequency: 20 * 1000, // sample every 20 secs
        duration: 10 // for 10 ms
        )));

  study.addTask(Task('Audio Recording Task')
    ..addMeasure(AudioMeasure(MeasureType(NameSpace.CARP, DataType.AUDIO),
        frequency: 10 * 60 * 1000, // sample sound every 10 min
        duration: 10 * 1000, // for 10 secs
        studyId: study.id))
    ..addMeasure(NoiseMeasure(MeasureType(NameSpace.CARP, DataType.NOISE),
        frequency: 10 * 60 * 1000, // sample sound every 10 min
        duration: 10 * 1000, // for 10 secs
        samplingRate: 500 // configure sampling rate to 500 ms
        )));

  study.addTask(SequentialTask('Task collecting a list of all installed apps')
    ..addMeasure(Measure(MeasureType(NameSpace.CARP, DataType.APPS))));
```` 

### Sampling Schemas

CARP Mobile Sensing have a notion of [Sampling Schemas](Schemas#sampling-schema). These can be used to set up a study in a much more convenient manner. For example, the following code sets up a study (almost) equivalent to the code above:

````dart
  Study study = Study('DF#4dD', 'user@cachet.dk',
      name: 'A outdoor activity study',
      dataEndPoint: FileDataEndPoint()
        ..bufferSize = 500 * 1000
        ..zip = true
        ..encrypt = false);

  // adding a set of specific measures from the `common` sampling schema to one overall task
  study.addTask(Task('Sensing Task #1')
    ..measures = SamplingSchema.common()
        .getMeasureList([DataType.PEDOMETER, DataType.LOCATION, DataType.ACTIVITY, DataType.WEATHER]));

```



## Data Collection

The [`runtime`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime/runtime-library.html) contains the main classes for running studies and collecting data. 

The `StudyExecutor` is responsible for executing a `Study`. For each `Task`, it starts a `TaskExecutor`, which collects data as specified in its `Measure` specification. 
Each measure has a `measureType` which is use to look up an appropriate `Probe` in the `ProbeRegistry`. The probe is initialized and started. 

Note that the `StudyExecutor` and `TaskExecutor` are themselves probes and hence work as a 'super probe'. This - amongst other things - imply that you can add `ProbeListener`s to a study manager.

Probes collect data as `Datum` objects. For example, the [`LocationDatum`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/location/LocationDatum-class.html) holds data on GPS data. When a probe has collected a datum object, it hand over this datum to the `DataEndPoint` of the study and notifies its listeners.

```dart
  // Create an executor that can execute this study.
  StudyExecutor executor = new StudyExecutor(study);
  // add `this` as a [ProbeListener] so we can update the log.
  // see the [notify()] method
  executor.addProbeListener(this);
  executor.initialize();
  executor.start();
```

There are four main types of probes:
 
 * `DatumProbe` -   a probe that collects one piece of data and then returns. 
                    Used to collect a single piece of information, which may take a while to collect. 
                    For example, network dependent sensors. 
 * `ListeningProbe` -   are triggered by a change in state within the underlying device or sensor. 
                        For example, the `AccelerometerProbe` register itself as a listener on the accelerometer and collects movement data via a callback method.
 * `PollingProbe` - are triggered at regular intervals, specified by its `interval` property in 
                    the `Measure`.

## Study and Data Management

The [`datastore`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/datastore/datastore-library.html) library contain classes for data mangement. 

The `DataManager` interface specify what data managers should do, including implementing the `uploadData(Datum data)` method for uploading data to this data manager. 
The `StudyManager` interface specify how to get a `Study`, e.g. from a remote server. Note that data backends often implements both interfaces. 

The available [Backends](Backends) are described on a separate wiki page.