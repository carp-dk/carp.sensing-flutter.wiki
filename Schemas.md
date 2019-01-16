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

The table below outlines the setting of these schemas (except `none` which just disables all measures).

````
             | common  |           |          | minimum
Type         | enabled | frequency | duration | enabled
-------------|:-------:|:---------:|:--------:|:------------
accelerometer| + | 324 | 34 | 34 | +


````


             | common  |           |          | minimum
Type         | enabled | frequency | duration | enabled
-------------|:-------:|:---------:|:--------:|:------------
`accelerometer` | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects accelerometer data.
`gyroscope` | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects gyroscope data.
`pedometer` | ok | ok | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects pedometer (step count) data from the device on-board sensor.
`light` | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects ambient light from the phone's front light sensor.
`battery` | ok | test | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Battery charging status and battery level.
`screen` | ok | ok | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Screen event (on/off/unlock).
`memory` | ok | test | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Free memory.
`location` | ok | test | [`location`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/location/location-library.html) | Location API on phone.
`connectivity` | ok | test | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Connectivity status.
`bluetooth` | ok | test | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Scanning nearby bluetooth devices.
`apps` | ok | test | [`apps`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/apps/apps-library.html) | List of installed apps.
`app_usage` | ok | test | [`app_usage`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/apps/apps-library.html) | List of installed apps.
`audio` | ok | ok | [`audio`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/audio/audio-library.html)  | Records audio from the device microphone.
`noise` | ok | ~ | [`audio`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/audio/audio-library.html)  | Detects ambient noise from the device microphone.
`activity` | ok | ok | [`activity`]() |  Activity as recognized by OS.
`phone_log` | ok | test | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of phone calls in/out.
`telephony` | ~ | N/A | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Telephony events (in/out-going).
`text_message_log` | ok | test | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of text messages (sms) in/out.
`text_message` | ok | test | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Text message (sms) events when received.
`apple_healthkit` | N/A | ~ |  [``]() | Health data from Apple HealthKit.
`google_fit` | ~ | N/A | [``]() | Health data from GoogleFit.
`weather`     |    yes     | yes     |    [`weather`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html )    | Current weather, and weather forecasting
`movisens`    |         |     |         |







# Privacy Schema