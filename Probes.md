This page contains an overview of the sensing probes, which are built-in to the `carp_mobile_sensing` framework. This list is constantly evolving as we release more and more support.

## Sensing Probes

Probes are cross-platform Flutter components that uses Dart platform channels to access the underlying OS-specific hardware sensor APIs. As explained in the [domain model](Domain-Model), each `Probe` is configured via a `Meassure`.

Probe         | Android | iOS | Measure | Probe | Description
--------------|:-------:|:---:|:-------:|:-----:|:------------
accelerometer | ok | test | [`Sensor`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_sensor_measure/SensorMeasure-class.html) | [`Accelerometer`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_movement_accelerometer_probe/AccelerometerProbe-class.html) | Collects accelerometer data.
gyroscope | ok | test | [`Sensor`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_sensor_measure/SensorMeasure-class.html) | [`Gyroscope`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_movement_gyroscope_probe/GyroscopeProbe-class.html) | Collects gyroscope data.
pedometer | ok | ok | [`Pedometer`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_pedometer_measure/PedometerMeasure-class.html) | [`Pedometer`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_movement_pedometer_probe/runtime_probes_movement_pedometer_probe-library.html) | Collects pedometer (step count) data from the local on-board sensor.
battery | ok | test | [`Battery`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_pedometer_measure/PedometerMeasure-class.html) | [`Battery`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_hardware_battery_probe/runtime_probes_hardware_battery_probe-library.html) | Collects battery status.




bluetooth     | ok | test | bardram | https://pub.dartlang.org/packages/flutter_blue
location      | ok | test | bardram | https://pub.dartlang.org/packages/location
battery       | ok | test | bardram | https://pub.dartlang.org/packages/battery
light         | ok | N/A | thomas | https://pub.dartlang.org/packages/light
phone log     | - | N/A | bardram | https://pub.dartlang.org/packages/phone_log
telephony     | - | N/A | bardram | https://pub.dartlang.org/packages/phone_state_i
connectivity  | ok | test | bardram | https://pub.dartlang.org/packages/connectivity
text messages | ok | N/A |  thomas | https://pub.dartlang.org/packages/sms
apps          | ok | N/A | thomas | https://pub.dartlang.org/packages/device_apps
screen        | ok | N/A | thomas | https://pub.dartlang.org/packages/screen_state
sound (ambient) | - | - | 
sound (recording) | - | - | 
activity recognition | - | - | bardram | https://pub.dartlang.org/packages/activity_recognition


      ok : implemented and tested
    test : implemented but not tested
       - : not implemented yet
     N/A : unavailable in OS

## Application Probes

Application probes collect application-specific data, such as the contact list, text messages, calendar entries, etc. Note that this is only applications running locally on the phone. Cloud-based applications -- such as Facebook, FitBit, Withings -- that has a cloud-based api is not accessed via the phone but via a server-to-server integration in the back-end (this is the software architecture design used in CARP as opposed to e.g. AWARE and the way they integrate to e.g. [FitBit](http://www.awareframework.com/plugin/?package=com.aware.plugin.fitbit)).

Application   | Status | Author | Note
:-------------|:------:|:-------|:-------------
Apple HealthKit | ? | bardram | https://pub.dartlang.org/packages/ios_health_kit
Google Fit | ? | thomas | 


## Wearable Probes

Wearable probes integrates to wearable devices (which are connected to the phone via e.g., Bluetooth) and collects data from them. These include consumer grade wearables like a smartwatch as well as medical devices like an ECG monitor.

Device        | Status | Note
:-------------|:------:|:-------------
[Cortrium C3](https://cortrium.com)   | N/A    | part of REAFEL
[Movisens EcgMove 4](https://www.movisens.com/en/products/ecgmove-4/)  | N/A    | 

Note that in the review

* Torous J, Powell AC. Current research and trends in the use of smartphone applications for mood disorders. Internet Interv. 2015;2(2). <doi:10.1016/j.invent.2015.03.002>.

they state that "None of the studies collected any data on physiology, despite such being increasingly possible especially in the form of heart rate or pulse monitoring through smartphones' sensors."

Hence, we should add support for this.