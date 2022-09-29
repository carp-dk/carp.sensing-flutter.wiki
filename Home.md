This is the wiki pages for the [CACHET Research Platform (CARP)](https://carp.cachet.dk) Mobile Sensing (CAMS) software. An overview and access to the software libraries are listed in the [main Github site](https://github.com/cph-cachet/carp.sensing-flutter).


> **NOTE** - This documentation is aligned with the CARP Mobile Sensing version `0.33.x` libraries.

## CARP Mobile Sensing Framework in Flutter

The CARP Mobile Sensing (CAMS) Flutter package [`carp_mobile_sensing`](https://pub.dartlang.org/packages/carp_mobile_sensing) is a programming framework for adding digital phenotyping capabilities to your mobile (health) app. 
CARP Mobile Sensing is designed to be used for collection of three main types of data:

 * passive sensing from onboard sensors on the phone (e.g., light, location, etc.)
 * collection of data from (wearable) devices and online services connected to the phone (e.g., heart rate, weather information, etc.)
 * active collection of data from the user (e.g., surveys, EMAs, questionnaires, etc.)

These wiki pages contains an overall documentation of the main [software architecture](1.-Software-Architecture) and [domain model](2.-Domain-Model) of the framework, and how to [use](3.-Using-CARP-Mobile-Sensing) and [extend](4.-Extending-CARP-Mobile-Sensing) it, plus a set of appendices providing details on measure types, data formats, data backends, and sampling schemas.

## Table of Content

1. [Software Architecture](1.-Software-Architecture) – the overall picture.
2. [Domain Model](2.-Domain-Model) – the detailed picture of the data model(s).
3. [Using CARP Mobile Sensing](3.-Using-CARP-Mobile-Sensing) – how to configure passive sensing in your app.
3. [The AppTask Model](4.-The-AppTask-Model) – how to collect data from the user in your app.
4. [Extending CARP Mobile Sensing](5.-Extending-CARP-Mobile-Sensing) – how to extends the framework, with a focus on new sensing capabilities and external (wearable) devices.
5. [Best Practice](6.-Best-Practice) – tips and trick, especially related to differences between Android and iOS.

**Appendices**

* [A - Measure Types](A.-Measure-Types)
* [B - Sampling Data Formats](B.-Sampling-Data-Formats)
* [C - Data Backends](C.-Data-Backends)

## Purpose and Goals

The overall goal of CAMS is to have a programming framework that helps building custom mobile sensing applications.

The basic scenario we want to support is to allow programmers to design and implement a custom mHealth app e.g. for [cardiovascular diseases](http://www.cachet.dk/research/studies/mcardia) or [diabetes](https://www.cachet.dk/research/studies/diafocus). Such an app would have its main focus on providing application-specific functionality for patients with either hearth rhythm problems or diabetes, which are two rather distinct application domains. 

However, the goal of a mobile sensing programming framework would be to enable the programmers to add mobile sensing capabilities in a 'flexible and simple' manner. This would include adding support for collecting data like ECG, location, activity, and step counts; to format this data according to different health data formats (like the [Open mHealth](https://www.openmhealth.org) formats); to use this data in the app (e.g. showing it to the user); and to upload it to a specific server, using a specific API (e.g. REST), in a specific format. 
The framework should be able to support different wearable devices for ECG  or glucose monitoring. Hence, focus is on software engineering support in terms of a sound programming API and runtime execution environment, which is being maintained as the underlying mobile phone operating systems are evolving. Moreover, focus is on providing an extensible API and runtime environment, which allow for adding application-specific data sampling, wearable devices, data formatting, data management, and data uploading functionality.

## Initial Example

The code listing below shows a simple Dart example of how to add sampling to a Flutter app. This basic example illustrates how sampling is configured, deployed, initialized and used in four basic steps; 

 1. a study protocol is defined; 
 2. the protocol is deployed,
 3. the runtime environment is created, initialized and started, and 
 4.  the stream of sampling events is consumed and used in the app. 

```dart
import 'package:carp_core/carp_core.dart';
import 'package:carp_mobile_sensing/carp_mobile_sensing.dart';

/// This is an example of how to set up a the most minimal study
Future<void> sensing() async {
  // create a study protocol
  SmartphoneStudyProtocol protocol = SmartphoneStudyProtocol(
    ownerId: 'AB',
    name: 'Track patient movement',
  );

  // define which devices are used for data collection
  // in this case, its only this smartphone
  Smartphone phone = Smartphone();
  protocol.addMasterDevice(phone);

  // automatically collect step count, ambient light, screen activity, and
  // battery level, while delaying the sampling by 10 seconds
  protocol.addTriggeredTask(
      DelayedTrigger(delay: Duration(seconds: 10)),
      BackgroundTask(name: 'Sensor Task')
        ..addMeasures([
          Measure(type: SensorSamplingPackage.PEDOMETER),
          Measure(type: SensorSamplingPackage.LIGHT),
          Measure(type: DeviceSamplingPackage.SCREEN),
          Measure(type: DeviceSamplingPackage.BATTERY),
        ]),
      phone);

  // use the on-phone deployment service
  DeploymentService deploymentService = SmartphoneDeploymentService();

  // create a study deployment using the protocol
  StudyDeploymentStatus status =
      await deploymentService.createStudyDeployment(protocol);

  String studyDeploymentId = status.studyDeploymentId;
  String deviceRolename = status.masterDeviceStatus!.device.roleName;

  // create and configure a client manager for this phone
  SmartPhoneClientManager client = SmartPhoneClientManager();
  await client.configure(deploymentService: deploymentService);

  // define the study to run based on id and role name
  // normally this is achieved from a study invitation
  // but here we just re-use the information in the [status] above
  Study study = Study(
    status.studyDeploymentId,
    status.masterDeviceStatus!.device.roleName,
  );

  // add the study and get the study runtime (controller)
  await client.addStudy(study);
  SmartphoneDeploymentController? controller = client.getStudyRuntime(study);

  // deploy the study on this phone
  await controller.tryDeployment();

  // configure the controller and start the study
  await controller.configure();
  controller.resume();

  // listening and print all data events from the study
  controller.data.forEach(print);
}
```

In essence, the core logic of CAMS can be broken up in three independent parts:

**1. Create and deploy a study protocol**

This entails:

1. create (or load) a [`StudyProtocol`](https://pub.dev/documentation/carp_core/latest/carp_core_protocols/StudyProtocol-class.html)
2. deploy the protocol in a [`DeploymentService`](https://pub.dev/documentation/carp_core/latest/carp_core_deployment/DeploymentService-class.html) like the CAMS-specific [`SmartphoneDeploymentService`](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartphoneDeploymentService-class.html).

**2. Load a study deployment for the smartphone and execute the sensing**

This entails:

1. creating and configuring a [`ClientManager`](https://pub.dev/documentation/carp_core/latest/carp_core_client/ClientManager-class.html) like the CAMS-specific [`SmartPhoneClientManager`](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartPhoneClientManager-class.html)
2. create a [`SmartphoneDeploymentController `](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartphoneDeploymentController-class.html) for executing the deployment
5. if needed, load and registers external `SamplingPackage`s
5. if needed, load and registers external `DataEndPoint`s and corresponding `DataManager`'s.
6. [configure](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartphoneDeploymentController/configure.html) and [resume](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartphoneDeploymentController/resume.html) the `SmartphoneDeploymentController `

**3. Use the data in the app**

If the generated data is to be used in the app (e.g., shown in the interface), listen in on the [`data`](https://pub.dev/documentation/carp_mobile_sensing/latest/runtime/SmartphoneDeploymentController/data.html) stream

--------------

Section 3 on [Using CARP Mobile Sensing](3.-Using-CARP-Mobile-Sensing) contains more details on this flow. But before digging in to this, read section 2 on the [Domain Model](2.-Domain-Model). 
Section 1 provide some technical details on the [CAMS Architecture](1.-Software-Architecture), but this should not be necessary to read before using CAMS.
Section 4 provides details on how to [extend CAMS](4.-Extending-CARP-Mobile-Sensing).
