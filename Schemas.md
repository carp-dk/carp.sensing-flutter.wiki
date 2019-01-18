CARP Mobile Sensing make extensive use of `schemas` to achieve higher-level functions. From version **0.3.0** the following schemas were introduced:

  * [Sampling Schema](#sampling-schema)
  * [Privacy Schema](#privacy-schema)

# Sampling Schema

As outlined in the [Domain Model](Domain-Model), sampling is configured by specifying a [`Measure`]() for each measure to be done. However, it can be tedious to specify all the details of the many different measures and it is, furthermore, not easy to know all of the nitty-gritty details of configuring probes (via measures). What is, for example, a good sampling frequency for accelerometer data? Or, what is a good window for bluetooth scanning? 

A [`SamplingSchema`]() is an easy way to configure sampling. There are two ways to use sampling schemas; you can [create your own](Extending#adding-sampling-schemas) or you can use some of the built-in schemas. 

A sampling schema can be specified and applied when creating a [`StudyController`](). For example, the following would create a study controller that uses the `common` sampling schema.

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
* [`none`]() - no sampling at all (used to stop sampling)

All of these schemas are available via factory methods on [`SamplingSchema`]().



The tables below outlines the setting of these schemas (except `none` which just disables all measures).


### `SamplingSchema.common`

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`accelerometer` | no      | 1s        |    10ms  | Not enabled pr. default. Sample every sec for 10 ms.
`gyroscope `    | no      | 1s        |    10ms  | Not enabled pr. default
`pedometer `    | yes     | 1h        |          | Once pr. hour
`light `        | yes     | 60s       |     1s   | Once pr. minute for 1 second
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`memory `       | no      | 10s       |          | Not enabled pr. default
`location `     | yes     |           |          | On every location event 
`connectivity ` | yes     |           |          | On every connectivity change event
`bluetooth `    | yes     | 1h        |      2s  | Not enables pr. default. Scans for 2 secs. every hour 
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
`audio `        | no      | 60s       |     2s   | Not enabled pr. default. Sample every min for 2 secs. 
`noise `        | yes     | 60s       |       2s | Sample every min for 2 secs.
`activity `     | yes     |           |          | On every activity detection
`phone_log `    | no      |           |          | Not enabled. 
`telephony `    | yes     |           |          | On every phone event
`text_message_log ` | no  |           |          | Not enabled. 
`text_message ` | yes     |           |          | On every text message event
`weather `      | yes     |   2h      |          | Sample every 2nd hour


### `SamplingSchema.light`

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`accelerometer` | no      | 1s        |    10ms  | Not enabled pr. default. Sample every sec for 10 ms.
`gyroscope `    | no      | 1s        |    10ms  | Not enabled pr. default
`pedometer `    | yes     | 1h        |          | Once pr. hour
`light `        | no      | 60s       |     1s   | Once pr. minute for 1 second
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`memory `       | no      | 10s       |          | Not enabled pr. default
`location `     | yes     |           |          | On every location event 
`connectivity ` | no      |           |          | On every connectivity change event
`bluetooth `    | no      | 1h        |      2s  | Not enables pr. default. Scans for 2 secs. every hour 
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
`audio `        | no      | 60s       |     2s   | Not enabled pr. default. Sample every min for 2 secs. 
`noise `        | yes     | 600s      |       2s | Sample every 10 min for 2 secs.
`activity `     | yes     |           |          | On every activity detection
`phone_log `    | no      |           |          | Not enabled. 
`telephony `    | no      |           |          | On every phone event
`text_message_log ` | no  |           |          | Not enabled. 
`text_message ` | no      |           |          | On every text message event
`weather `      | no      |   2h      |          | Not enabled. 


### `SamplingSchema.minimum`

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`accelerometer` | no      | 1s        |    10ms  | Not enabled pr. default. Sample every sec for 10 ms.
`gyroscope `    | no      | 1s        |    10ms  | Not enabled pr. default
`pedometer `    | no      | 1h        |          | Once pr. hour
`light `        | no      | 60s       |     1s   | Once pr. minute for 1 second
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`memory `       | no      | 10s       |          | Not enabled pr. default
`location `     | no      |           |          | On every location event 
`connectivity ` | no      |           |          | On every connectivity change event
`bluetooth `    | no      | 1h        |      2s  | Not enables pr. default. Scans for 2 secs. every hour 
`apps `         | yes     | 24h       |          | Once a day
`app_usage `    | yes     | 1h        |      1h  | Once pr. hour for the last hour
`audio `        | no      | 60s       |     2s   | Not enabled pr. default. Sample every min for 2 secs. 
`noise `        | no      | 60s       |       2s | Sample every min for 2 secs.
`activity `     | no      |           |          | On every activity detection
`phone_log `    | no      |           |          | Not enabled. 
`telephony `    | no      |           |          | On every phone event
`text_message_log ` | no  |           |          | Not enabled. 
`text_message ` | no      |           |          | On every text message event
`weather `      | no      |   2h      |          | Not enabled pr. default. Sample every 2nd hour





# Privacy Schema