*THIS PAGE IS NOT UPDATED TO THE LATEST VERSION OF THE PACKAGE...*

The main purpose of this library is to extend it with domain-specific studies, tasks, measures, probes, and datums (i.e., data).
This is done by implementing classes that inherits from the (abstract) classes in the library.

There are a couple of ways to extend the library according to the following scenarios:

* [Adding new sensing capabilities](#adding-new-sensing-capabilities)  (Measures and Probes)
* [Adding a Sampling Schema](#adding-sampling-schemas)
* [Adding a Data and/or Study Manager]()

## Adding New Sensing Capabilities

If you want to add new sensing capabilities you would basically create new classes of 

* `Measure` - specifies what to collect and how.
* `Datum` - specifies the data model of the data collected
* `Probe` - specifies how data is collected

See e.g. the [`location`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/location/location-library.html) library for an example of how these three classes are created for sampling location data.

## Adding Sampling Schemas

A new `SamplingSchema` can be created to address domain-specific sampling. The following example creates an outdoor activity sampling schema

````dart
  SamplingSchema activitySchema = SamplingSchema(name: 'Connectivity Sampling Schema', powerAware: true)
    ..measures.addEntries([
      MapEntry(DataType.PEDOMETER,
          PeriodicMeasure(MeasureType(NameSpace.CARP, DataType.PEDOMETER), enabled: true, frequency: 60 * 60 * 1000)),
      MapEntry(DataType.SCREEN, Measure(MeasureType(NameSpace.CARP, DataType.SCREEN), enabled: true)),
      MapEntry(DataType.LOCATION, Measure(MeasureType(NameSpace.CARP, DataType.LOCATION), enabled: true)),
      MapEntry(
          DataType.NOISE,
          PeriodicMeasure(MeasureType(NameSpace.CARP, DataType.NOISE),
              enabled: true, frequency: 60 * 1000, duration: 2 * 1000)),
      MapEntry(DataType.ACTIVITY, Measure(MeasureType(NameSpace.CARP, DataType.ACTIVITY), enabled: true)),
      MapEntry(DataType.WEATHER,
          WeatherMeasure(MeasureType(NameSpace.CARP, DataType.WEATHER), enabled: true, frequency: 2 * 60 * 60 * 1000))
    ]);

````


## Adding a New Data and/or Study Manager

By implementing the interfaces (which actually are abstract classes in Dart) of `StudyManager` and `DataManager` you can create new ways 
to get a study protocol and to store data. 

The library also provide a `AuthenticationManager` interface. 
This can be used to implement authentication on a (remote) data and/or study manager. 