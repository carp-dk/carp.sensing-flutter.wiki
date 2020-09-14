The tables below outlines the setting of each of the default schemas (except `maximum` and `none` which just enables or disables all measures, respectively).

* [`common`](#samplingschemacommon) - a default, most common configuration of all known measures
* `maximum` - using the `common` default configuration of all probes, but enabling all measures
* [`light`](#samplingschemalight) - a light configuration, enabling low-frequent sampling but with good coverage
* [`minimum`](#samplingschemaminimum) - a minimum set of measures, with a minimum sampling rate
* `none` - no sampling at all (used to pause sampling)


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
`connectivity`  | yes     |           |          | On every connectivity change event
`bluetooth`     | yes     | 10m       |      5s  | Scans for 5 secs. every 10 min. 
`wifi`          | yes     | 60s       |          | Scans for wifi B/SSID every 60 sec. 
**`apps`**      |         |           |          |
`apps`          | yes     | 24h       |          | Once a day
`app_usage`     | yes     | 1h        |      1h  | Once pr. hour for the last hour
**`communication`**   |         |           |          |
`phone_log`     | no      |           |    30d   | Not enabled. Default setting is 30 days of log
`telephony`     | yes     |           |          | On every phone event
`text_message_log` | no  |           |          | Not enabled. Default setting is the entire log
`text_message`  | yes     |           |          | On every text message event
`calendar`      | yes     |  24h      |  +/-1d   | Once pr. day, collecting events one day back and one day ahead
**`context`**   |         |           |          |
`location`      | yes     |           |          | On request 
`geolocation`   | yes     |           |          | On every location event 
`activity`      | yes     |           |          | On every activity detection
`weather`       | yes     |   1h      |          | On request
`air_quality`   | yes     |   1h      |          | On request
`mobility`      | yes     |   1h      |          | On every mobility feature event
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
`connectivity`  | yes     |           |          | On every connectivity change event
`wifi`          | yes     | 60s       |          | Scans for wifi B/SSID every 60 sec. 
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


