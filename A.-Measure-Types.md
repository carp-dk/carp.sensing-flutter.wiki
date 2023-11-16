

This page contains an overview of the measure types available in sampling packages; both packages that are are built-in to the [carp_mobile_sensing](https://pub.dev/packages/carp_mobile_sensing) framework, as well as the external ones. 
This list is constantly evolving as we release more and more support.

## Measure Type Format

The [`dataType`](https://pub.dev/documentation/carp_core/latest/carp_core_common/Measure/dataType.html) of a [`Measure`](https://pub.dev/documentation/carp_core/latest/carp_core_common/Measure-class.html) specify what type of data to collect. 
This string version of this [`DataType`](https://pub.dev/documentation/carp_core/latest/carp_core_common/DataType-class.html) is typically on the "namespace" + "name" format, where the namespace typically is `dk.cachet.carp` and the name is the measure `type`:

```
  dk.cachet.carp.<type>
```

The `type` is specified in the tables below.

## Event-based vs. One-Time Measures

Most measures are **event-based** (EB), i.e., once triggered they continuously sample data from its sensor. For example, collecting a step count event every time a step is detected on the phone. 
However, some measures are **one-time** (OT), i.e. sampling one piece of data when triggered. For example, collecting location data.

It is important to know the type (EB vs. OT) of a measure since an event-based measure can be started and run until stopped, whereas a one-time measure needs to be triggered in order to sample data. This can, for example, be done periodically using appropriate triggers, like the [`PeriodicTrigger`](https://pub.dev/documentation/carp_mobile_sensing/latest/domain/PeriodicTrigger-class.html).  

The difference when specifying the study protocol is illustrated below.
The first task added to the protocol contains a one-time measure (device info) which is triggered only once.
The second task contains a set of event-based measures that are triggered to start immediately and keep sampling data based on events.
The third task collects location (one-time measure) periodically every 5 minutes. 

```dart
  // Collect device info only once, when this study is deployed.
  protocol.addTaskControl(
    OneTimeTrigger(),
    BackgroundTask(
        measures: [Measure(type: DeviceSamplingPackage.DEVICE_INFORMATION)]),
    phone,
  );

  // Immediately start collecting step count, ambient light, screen activity, and
  // battery level events. Alle event-based measures.
  protocol.addTaskControl(
    ImmediateTrigger(),
    BackgroundTask(measures: [
      Measure(type: SensorSamplingPackage.STEP_COUNT),
      Measure(type: SensorSamplingPackage.AMBIENT_LIGHT),
      Measure(type: DeviceSamplingPackage.SCREEN_EVENT),
      Measure(type: DeviceSamplingPackage.BATTERY_STATE),
    ]),
    phone,
  );

  // Add a background task that collects location regularly
  protocol.addTaskControl(
    PeriodicTrigger(period: Duration(minutes: 5)),
    BackgroundTask(measures: [
      (Measure(type: ContextSamplingPackage.CURRENT_LOCATION)),
    ]),
    locationService);
```

Each [`SamplingPackage`](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SamplingPackage-class.html) provides a list of what types of measures it supports using the [`dataTypes`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime/SamplingPackage/dataTypes.html) property.
Each sampling package also comes with a [default sampling schema](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SamplingPackage/samplingSchemes.html) for each of its measure types (if needed). 


## Available Measure Types

CAMS comes with a large set of predefined measure types, each available in different sampling packages. Some measures are [part of CAMS](#built-in-sampling-packages), others are available in [separate sampling packages](#external-sampling-packages), and some are part of [device-specific sampling packages](#wearable-device-sampling-packages).

### Built-in Sampling Packages

Type         | Android | iOS | Package | OT/EB | Description
:------------|:-------:|:---:|:--------|:-----:|-------------
`accelerometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB | Collects accelerometer data.
`gyroscope` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB |  Collects gyroscope data.
`magnetometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB |  Collects magnetometer data.
`periodic_ accelerometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB |  Collects accelerometer data periodically.
`periodic_ gyroscope` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB | Collects gyroscope data periodically.
`periodic_ magnetometer ` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB | Collects magnetometer data periodically.
`pedometer` | + | + | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB |  Collects step count events since last system reboot from the device on-board sensor.
`light` | + | - | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | EB | Collects ambient light from the phone's front light sensor.
`device` | + | + | [`device`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/device/device-library.html) | OT |  Basic device information.
`battery` | + | + | [`device`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/device/device-library.html) | EB |  Battery charging status and battery level.
`screen` | + | - | [`device`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/device/device-library.html) | EB |  Screen event (on/off/unlock).
`memory` | + | - | [`device`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/device/device-library.html) | EB |  Free memory.
`timezone` | + | - | [`device`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/device/device-library.html) | OT |  Timezone of the device.

### External Sampling Packages

Type         | Android | iOS | Package | OT/EB | Description
:------------|:-------:|:---:|:--------|:-----:|-------------
`location` | + | + | [`context`](https://pub.dartlang.org/packages/carp_context_package) | OT | Request the current location of the phone.
`geolocation` | + | + | [`context`](https://pub.dartlang.org/packages/carp_context_package) | EB | Listens to the stream of location changes from the phone's OS.
`activity ` | + | + | [`context`](https://pub.dartlang.org/packages/carp_context_package) | EB | Activity as recognized by OS.
`weather`     |    +     | +     |    [`context`](https://pub.dartlang.org/packages/carp_context_package ) | OT | Local weather and weather forecast of the current location of the phone
`air_quality`     |    +     | +     |    [`context`](https://pub.dartlang.org/packages/carp_context_package) | OT | Air quality of the current location of the phone (from land-based stations)
`geofence`     |    +     | +     |    [`context`](https://pub.dartlang.org/packages/carp_context_package) | EB | Tracking entry, dwell, and exit event in circular geofences
`mobility`     |    +     | +     |    [`context`](https://pub.dartlang.org/packages/carp_context_package) | EB | Collects mobility features from the [`mobility_features`](https://pub.dev/packages/mobility_features) plugin.
`bluetooth` | + | + | [`connectivity`](https://pub.dartlang.org/packages/carp_connectivity_package) | EB | Scanning nearby bluetooth devices.
`wifi` | + | +* | [`connectivity`](https://pub.dartlang.org/packages/carp_connectivity_package) | EB | Collects SSID and BSSID from connected wifi networks.
`connectivity` | + | + | [`connectivity`](https://pub.dartlang.org/packages/carp_connectivity_package) | OT | Connectivity status.
`audio` | + | + | [`audio`](https://pub.dartlang.org/documentation/carp_audio_package/latest/)  | OT | Records audio from the device microphone.
`noise` | + | + | [`audio`](https://pub.dartlang.org/documentation/carp_audio_package/latest/)  | EB | Detects ambient noise from the device microphone.
`phone_log` | + | - | [`communication`](https://pub.dartlang.org/packages/carp_communication_package) | OT | Log of phone calls in/out.
`telephony` | ~ | - | [`communication`](https://pub.dartlang.org/packages/carp_communication_package) | EB | Telephony events (in/out-going).
`text_message_log` | + | - | [`communication`](https://pub.dartlang.org/packages/carp_communication_package) | OT | Log of text messages (sms) in/out.
`text_message` | + | - | [`communication`](https://pub.dartlang.org/packages/carp_communication_package) | EB | Text message (sms) events when received.
`calendar` | + | + | [`communication`](https://pub.dartlang.org/packages/carp_communication_package) | OT | Collects all calendar events from all calendars on the phone.
`health` | + | + | [`health`](https://pub.dev/packages/carp_health_package) | OT | Collects different types of health data from Apple Health or Google Fit available on the phone.
`survey` | + | + | [`survey`](https://pub.dev/packages/carp_survey_package) | OT | Collects data from surveys (questionnaires) via the [Research Package](https://pub.dev/packages/research_package) including cognitive assessments from the [Cognition Package](https://pub.dev/packages/cognition_package).
`apps` | + | - | [`apps`](https://pub.dartlang.org/packages/carp_apps_package) | OT | List of installed apps.
`app_usage` | + | - | [`apps`](https://pub.dartlang.org/packages/carp_apps_package) | OT | List of app usage.

```
Notes:
 * : not available on iOS >= 13
```

### Wearable Device Sampling Packages

Type         | Android | iOS | Package | Description
-------------|:-------:|:---:|:--------|:------------
`movisens`   | + | - | [`movisens`](https://pub.dev/packages/carp_movisens_package) | Activity and Heart Rate Monitoring using the [Movisens](https://www.movisens.com/en/) [Move4](https://www.movisens.com/en/products/activity-sensor/) and [EcgMove4](https://www.movisens.com/en/products/ecg-sensor/) devices.
`esense` | + | + | [`esense`](https://pub.dev/packages/carp_esense_package) | Inertial measurement unit (IMU) sensor events and button press/release events from the [eSense](http://www.esense.io) device.
`polar` | + | + | [`polar`](https://pub.dev/packages/carp_polar_package) | Inertial measurement (accelerometer, gyroscope, magnetometer) and heart rate (ECG, PPI, PPG, HR) data from the [Polar](http://www.polar.com) devices.


```
 + : implemented and tested
 - : unavailable in OS
 ~ : not implemented yet
```