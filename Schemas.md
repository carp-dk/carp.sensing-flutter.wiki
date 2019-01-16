CARP Mobile Sensing make extensive use of `schemas` to achieve higher-level functions. From version 0.3.0 the following schemas were introduced:

  * [Sampling Schema](#sampling-schema)
  * [Privacy Schema](#privacy-schema)

# Sampling Schema

As outlined in the [Domain Model](Domain-Model), sampling is configured by specifying a [`Measure`]() for each measure to be done. However, it can be tedious to specify all the details of the many different measures and it is, furthermore, not easy to know all of the nitty-gritty details of configuring probes (via measures). What is, for example, a good sampling frequency for accelerometer data? Or, what is a good window for bluetooth scanning? 

A [`SamplingSchema`]() is an easy way to configure sampling. CARP Mobile Sensing comes with a set of built-in sampling schemas:

* [`common`]() - a default, most common configuration of all known measures
* [`light`]() - a light configuration, enabling low-frequent sampling but with good coverage
* [`minimum`]() - a minimum set of measures, with a minimum sampling rate
* [`none`]() - no sampling at all (used to stop sampling)

All of these schemas are available via factory methods on [`SamplingSchema`]().

The tables below outlines the setting of these schemas (except `none` which just disables all measures).


## `SamplingSchema.common`

Type            | enabled | frequency | duration | Notes
----------------|:-------:|:---------:|:--------:|:---------------------------
`accelerometer` | no      | 1,000 ms  |    20 ms | Not enabled pr. default. Sample every sec for 20 ms.
`gyroscope `    | no      | 1,000 ms  |    20 ms | Not enabled pr. default
`pedometer `    | yes     | 3,600 s   |          | Once pr. hour
`light `        | no      | 60 s      |     1 s  | Once pr. minute for 1 second
`battery `      | yes     |           |          | Pr. battery change event
`screen `       | yes     |           |          | On every screen event
`memory `       | no      | 10 s      |          | Not enabled pr. default
`location `     | yes     |           |          | On every location event 
`connectivity ` | yes     |           |          | On every connectivity change event
`bluetooth `    | no      | 3,600 s   |      2 s | Not enables pr. default. Scans for 2 secs. every hour 
`apps `         | yes     | 24 h      |          | Once a day
`app_usage ` | yes     | 234       |       234| 
`audio ` | yes     | 234       |       234| 
`noise ` | yes     | 234       |       234| 
`activity ` | yes     | 234       |       234| 
`phone_log ` | yes     | 234       |       234| 
`telephony ` | yes     | 234       |       234| 
`text_message_log ` | yes     | 234       |       234| 
`text_message ` | yes     | 234       |       234| 
`weather ` | yes     | 234       |       234| 
`accelerometer` | yes     | 234       |       234| 







# Privacy Schema