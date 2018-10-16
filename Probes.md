This page contains an overview of the sensing probes, which are built-in to the `carp_mobile_sensing` framework. This list is constantly evolving as we release more and more support.

## Sensing Probes

Probes are cross-platform Flutter components that uses Dart platform channels to access the underlying OS-specific hardware sensor APIs. As explained in the [domain model](Domain-Model), each `Probe` is configured via a `Meassure` and collects data items called `Datum`s.

Probe         | Android | iOS | Library | Description
--------------|:-------:|:---:|:-------:|:------------
accelerometer | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects accelerometer data.
gyroscope | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects gyroscope data.
pedometer | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects pedometer (step count) data from the device on-board sensor.
light | ok | test | [`sensors`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/sensors/sensors-library.html) | Collects ambient light from the phone's front light sensor.
battery | ok | test | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Battery charging status and battery level.
screen | ok | test | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Screen activity (on/off/unlock).
memory | ok | test | [`hardware`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/hardware/hardware-library.html) | Free memory.
location | ok | test | [`location`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/location/location-library.html) | Location API on phone.
connectivity | ok | test | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Connectivity status.
bluetooth | ok | test | [`connectivity`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/connectivity/connectivity-library.html) | Scanning nearby bluetooth devices.
phone calls | ok | test | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of phone calls in/out.
text messages | ok | test | [`communication`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/communication/communication-library.html) | Log of text messages (sms) in/out.
apps | ok | test | [`apps`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/apps/apps-library.html) | List of installed apps.







battery | ok | test | [`Battery`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_hardware_measures/BatteryMeasure-class.html) | [`Battery`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_hardware_battery_probe/runtime_probes_hardware_battery_probe-library.html) | Collects battery status.
bluetooth | ok | test | [`Bluetooth`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_connectivity_measures/BluetoothMeasure-class.html) | [`Bluetooth `](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_connectivity_bluetooth_probe/BluetoothProbe-class.html) | Bluetooth info on nearby devices.
light | ok | N/A | [`Light`]() | [`Light`]() | Ambient light.
location | ok | test | [`Location`]() | [`Location`]() | Location data from phone location API (e.g. GPS).
connectivity | ok | test | [`Connectivity`]() | [`Connectivity`]() | Connectivity status.
apps | ok | test | [`Apps`]() | [`Apps`]() | List of installed apps.
screen | ok | N/A | [`Screen`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/domain_measures_hardware_measures/ScreenMeasure-class.html) | [`Screen`](https://pub.dartlang.org/documentation/carp_mobile_sensing/latest/runtime_probes_hardware_screen_probe/runtime_probes_hardware_screen_probe-library.html) | Screen event (on/off/lock).
 |  | |  |  | 
telephony | - | N/A | [`Telephony`]() | [`Telephony`]() | Telephony events (in/out-going).
sound (ambient) | - | - | [`Sound`]() | [`Sound`]() | Ambient sound.
activity recognition | - | - | [`Activity`]() | [`Activity`]() | Activity as recognized by OS.


```
  ok : implemented and tested
test : implemented but not tested
 N/A : unavailable in OS
   - : not implemented yet
```

## Application Probes

Application probes collect application-specific data, such as the contact list, text messages, calendar entries, etc. Note that this is only applications running locally on the phone. Cloud-based applications -- such as Facebook, FitBit, Withings -- that has a cloud-based api is not accessed via the phone but via a server-to-server integration in the back-end (this is the software architecture design used in CARP as opposed to e.g. AWARE and the way they integrate to e.g. [FitBit](http://www.awareframework.com/plugin/?package=com.aware.plugin.fitbit)).

Probe         | Android | iOS | Measure | Probe | Description
--------------|:-------:|:---:|:-------:|:-----:|:------------
text messages | ok | N/A | [`TextMessage`]() | [`TextMessage`]() | Collects all text/sms messages.
phone log | - | N/A | [`PhoneLog`]() | [`PhoneLog`]() | All in/out phone calls.
Apple HealthKit | - | N/A | [``]() | [``]() | Health data from Apple HealthKit.
Google Fit | N/A | - | [``]() | [``]() | Health data from GoogleFit.