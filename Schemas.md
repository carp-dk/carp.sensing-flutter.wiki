CARP Mobile Sensing make extensive use of `schemas` to achieve higher-level functions. From version **0.3.0** the following schemas were introduced:

  * [Sampling Schema](#sampling-schema)
  * [Privacy Schema](#privacy-schema)

# Sampling Schema

As outlined in the [Domain Model](Domain-Model), sampling is configured by specifying a [`Measure`]() for each measure to be done. However, it can be tedious to specify all the details of the many different measures and it is, furthermore, not easy to know all of the nitty-gritty details of configuring probes (via measures). What is, for example, a good sampling frequency for accelerometer data? Or, what is a good window for bluetooth scanning? 

A [`SamplingSchema`]() is an easy way to configure sampling. There are two ways to use sampling schemas; you can [create your own](Extending#adding-sampling-schemas) or you can use some of the built-in schemas. 

A sampling schema can be specified and applied when creating a [`StudyController`](). For example, the following would create a study controller that adapts the measures in `study` to the `common` sampling schema.

````dart
  StudyController controller = StudyController(
    study,
    samplingSchema: SamplingSchema.common(),
  );

  controller.initialize();
  controller.start();

  // listening on all data events from the study
  controller.events.forEach(print);
````

CARP Mobile Sensing comes with a set of built-in sampling schemas:

* [`common`]() - a default, most common configuration of all known measures
* [`maximum`]() - using the `common` default configuration of all probes, but enabling all measures
* [`light`]() - a light configuration, enabling low-frequent sampling but with good coverage
* [`minimum`]() - a minimum set of measures, with a minimum sampling rate
* [`none`]() - no sampling at all (used to pause sampling)

All of these schemas are available via factory methods on [`SamplingSchema`]().

These default schemas can be used to create your own `Study`. For example, if you want to use the default (`common`) schema when creating a `study`, then do like this:

````dart
 Study study = Study('DF#4dD', 'user@cachet.dk')
        ..name = 'CARP Mobile Sensing - default configuration'
        ..dataEndPoint = DataEndPoint(DataEndPointType.PRINT)
        ..addTask(Task()..measures = SamplingSchema.common(namespace: NameSpace.CARP).measures.values.toList());
````

The tables below outlines the setting of these schemas (except `none` which just disables all measures).


### `SamplingSchema.common`

This schema enables most of the measures, except the accelerometer and gyroscope sensor which generates a lot of data, and audio recording, phone log, and sms log which can be problematic from a privacy point-of-view.

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
**`device`**    |         |           |          |
`device`        | yes     |           |          | Once pr. study
`battery`       | yes     |           |          | Pr. battery change event
`screen`        | yes     |           |          | On every screen event
`memory`        | yes     | 60s       |          | Once every minute
**`sensors`**   |         |           |          |
`accelerometer` | no      | 1s        |    10ms  | Not enabled pr. default. Sample every sec for 10 ms
`gyroscope`     | no      | 1s        |    10ms  | Not enabled pr. default. Sample every sec for 10 ms
`pedometer`     | yes     | 1h        |          | Once pr. hour
`light`         | yes     | 60s       |     1s   | Once pr. minute for 1 second
**`connectivity`**   |         |           |          |
`connectivity ` | yes     |           |          | On every connectivity change event
`bluetooth `    | yes     | 1h        |      2s  | Not enables pr. default. Scans for 2 secs. every hour 
**`apps`**      |         |           |          |
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
**`communication`**   |         |           |          |
`phone_log `    | no      |           |    30d   | Not enabled. Default setting is 30 days of log
`telephony `    | yes     |           |          | On every phone event
`text_message_log ` | no  |           |          | Not enabled. Default setting is the entire log
`text_message ` | yes     |           |          | On every text message event
**`context`**   |         |           |          |
`location`      | yes     |           |          | On every location event 
`activity `     | yes     |           |          | On every activity detection
`weather `      | yes     |   1h      |          | Sample every hour
**`audio`**   |         |           |          |
`audio `        | no      | 60s       |     2s   | Not enabled pr. default. Sample every min for 2 secs. 
`noise `        | yes     | 60s       |       2s | Sample every min for 2 secs.


### `SamplingSchema.light`

The following table only shows the **enabled** measures in this schema. The default setting are similar to the setting in the `common` schema above. 

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`pedometer `    | yes     | 1h        |          | Once pr. hour
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`location `     | yes     |           |          | On every location event 
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
`noise `        | yes     | 60s       |       2s | Sample every min for 2 secs.
`activity `     | yes     |           |          | On every activity detection


### `SamplingSchema.minimum`

The following table only shows the **enabled** measures and their settings in this schema.


Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
`location `     | yes     |           |          | On every location event 



# Privacy Schema