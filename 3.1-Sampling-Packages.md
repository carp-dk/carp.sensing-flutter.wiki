This page contains an overview of the sensing probes, which are built-in to the `carp_mobile_sensing` framework. This list is constantly evolving as we release more and more support.

## Sensing Probes

Probes are cross-platform Flutter components that uses Dart platform channels to access the underlying OS-specific hardware sensor APIs. As explained in the [domain model](Domain-Model), each `Probe` is configured via a `Meassure` and collects data items called `Datum`s.

The probe `type` are listed in the [`ProbeRegistry`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime/ProbeRegistry-class.html) class as constants.

Type         | Android | iOS | Library | Description
-------------|:-------:|:---:|:-------:|:------------
`accelerometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects accelerometer data.
`gyroscope` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects gyroscope data.
`pedometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects pedometer (step count) data from the device on-board sensor.
`light` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects ambient light from the phone's front light sensor.
`device` | + | + | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Basic device information.
`battery` | + | + | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Battery charging status and battery level.
`screen` | + | +| [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Screen event (on/off/unlock).
`memory` | + | + | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Free memory.
`location` | + | + | [`location`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/location/location-library.html) | Location API on phone.
`connectivity` | + | + | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Connectivity status.
`bluetooth` | + | + | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Scanning nearby bluetooth devices.
`apps` | + | + | [`apps`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/apps/apps-library.html) | List of installed apps.
`app_usage` | + | + | [`app_usage`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/apps/apps-library.html) | List of installed apps.
`audio` | + | + | [`audio`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/audio/audio-library.html)  | Records audio from the device microphone.
`noise` | + | ~ | [`audio`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/audio/audio-library.html)  | Detects ambient noise from the device microphone.
`activity` | + | + | [`activity`]() |  Activity as recognized by OS.

## Application Probes

Application probes collect application-specific data, such as the contact list, text messages, calendar entries, etc. Note that this is only applications running locally on the phone. Cloud-based applications -- such as Facebook, FitBit, Withings -- that has a cloud-based API is not accessed via the phone but via a server-to-server integration in the back-end (this is the software architecture design used in CARP as opposed to e.g. AWARE and the way they integrate to e.g. [FitBit](http://www.awareframework.com/plugin/?package=com.aware.plugin.fitbit)).

Type          | Android | iOS | Library | Description
--------------|:-------:|:---:|:-------:|:------------
`phone_log` | + | + | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of phone calls in/out.
`telephony` | ~ | - | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Telephony events (in/out-going).
`text_message_log` | + | + | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of text messages (sms) in/out.
`text_message` | + | + | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Text message (sms) events when received.
`apple_healthkit` | - | ~ |  [``]() | Health data from Apple HealthKit.
`google_fit` | ~ | - | [``]() | Health data from GoogleFit.


## 3rd Party Probes

3rd party probes collect data from 3rd party APIs. This can be web-based APIs (such as the `weather` probe) or from bluetooth connected devices (like the `movisens` sensors).

Type          | Android | iOS | Library | Description
--------------|:-------:|:---:|:-------:|:------------
`weather`     |    +     | +     |    [`weather`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html )    | Current weather, and weather forecasting
`movisens`    |    ~     | ~    |         | Integration to the Movisens [Move4](https://www.movisens.com/en/products/activity-sensor/) and [EcgMove4](https://www.movisens.com/en/products/ecg-sensor/).

```
 + : implemented and tested
 - : unavailable in OS
 ~ : not implemented yet
```