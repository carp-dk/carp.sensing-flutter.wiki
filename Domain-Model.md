The [`carp_mobile_sensing`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/) library makes use of a set of core [`domain`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain/domain-library.html) concepts which can be related to setting up a `Study`, collecting `Datum`s via `Probe`s and handing it over to a `DataBackend`.

## Study

Data collection is configures as a `Study`. A `Study` holds a set of `Task`s which again hold a set of `Measure`s.

`  Study---*Task---*Meassure`
    
A `Study` can be fetched via a `StudyManager`.

There are two types of tasks; the `SequentialTask` which takes all its measures in sequence, and `ParallelTask`, which starts immediately and runs all measures in parallel. Note that most measures are done either in an polling manner or as listeners to the underlying sensors. Hence, most measures run infinitely and in parallel. 

The `Measure` specify what to measure. The `Measure` class can be extended to specify specific measures. For example, the `PollingProbeMeasure` specify the `frequency` and `duration` of data collection by polling a [probe](Probe) on a regular basis.

If you don't want to extend the `Measure` class, you can add configuration to its `configuration` as simple String key-value pairs.


An example of creating a `Study` is shown here:

```dart
  // Instantiate a new study
  Study study = new Study("1234", "user@dtu.dk", name: "Test study #1");

  // Create a parallel task to hold measures
  Task task = new ParallelTask("Simple Task");

  // Create a battery and location measures and add them to the task
  // Both are listening on events from changes from battery and location
  task.addMeasure(new BatteryMeasure(ProbeRegistry.BATTERY_MEASURE));
  task.addMeasure(new LocationMeasure(ProbeRegistry.LOCATION_MEASURE));

  // Create a measure for collecting text messages
  // Add some specific configuration to it, which later can be used by the probe.
  Measure measure = new Measure(ProbeRegistry.TEXT_MESSAGE_MEASURE);
  measure.configuration["store_message_body"] = "false";
  task.addMeasure(measure);
  
``` 





## Data Collection

The `TaskExecutor` collects data for a `Task` as specified in the task's `Measure`s.
The TaskExecutor used a `Probe` for each `Measure`, and each probe collects a piece of data called a `Datum`.
Data (i.e., `Datum`s) are handed over to the task executor's `DataManager`.


There are four main types of probes:
 
 * `DatumProbe` -   a probe that collects one piece of data and then returns. 
                    Used to collect a single piece of information, which may take a while to collect. 
                    For example, network dependent sensors. 
 * `ListeningProbe` -   are triggered by a change in state within the underlying device or sensor. 
                        For example, the `AccelerometerProbe` register itself as a listener on the accelerometer and collects movement data via a callback method.
 * `PollingProbe` - are triggered at regular intervals, specified by its `interval` property in 
                    the `Measure`.
 * `SurveyProbe` -  can issue a survey for the user to fill out.
                    Is not implemented (yet).


  