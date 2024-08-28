This page provides an overview of how to contribute to the development of the CCIPS controller. Whether you want to fix bugs, add new features, or optimize the existing codebase, this guide will help you get started.
## Prerequisites
* Java Development Kit (JDK) version 8 or higher (required for ONOS development).
* Maven for building the project.
* Git for version control.
* Docker for container management and testing.

## Understanding Netconf in ONOS <img src="https://wiki.onosproject.org/favicon.ico" alt="ONOS Logo" width="30"/> 
[link](https://wiki.onosproject.org/display/ONOS/NETCONF)

Netconf (Network Configuration Protocol) is a critical part of the CCIPS controller that allows the ONOS controller to communicate and manage Netconf-capable devices. The following sections summarize the key classes and interfaces used for handling Netconf devices in ONOS, giving developers a clear understanding of how devices are tracked, connected, and managed.

### Key Classes and Interfaces
* **NetconfController.java**: tracks all the NETCONF devices, serves as a one stop for connecting and obtaining a device and (un)register listeners on device events.
* **NetconfDevice.java**: represents a NETCONF capable device connected to the ONOS core with his own NetconfSession.
* **NetconfSession.java**: Interface representing the transport connection to a Netconf device. It provides a single access point for performing operations such as get-config and edit-config.
* **NetconfDeviceListener.java**:  Listens for device connection and disconnection events, notifying ONOS when a device becomes available or is removed.
* **NetconfDeviceOutputEventListener.java**: Receives notifications and replies from the device, including errors, allowing ONOS to react to real-time device events.

![s](https://docs.google.com/drawings/d/1_MH8iTJ8Lm6uMcndp2m0AaX8aGaGSUVfqa0vxASsf4Q/pub?w=960&h=720)

The following code highlights the workflow in ONOS for interacting with a Netconf device. The key concept here is understanding how to access a NetconfSession and use it to perform various Netconf operations.
```java
@Reference(cardinality = ReferenceCardinality.MANDATORY)
protected NetconfController deviceController;

String uri_device = "netconf:172.0.0.3:830";
DeviceId new_device = DeviceId.deviceId(uri_device);
NetconfSession newDeviceSession = deviceController.getNetconfDevice(new_device).getSession();
newDeviceSession.editConfig(DatastoreId.datastore("running"), mode, CONFIGURATION_XML);
```
The code begins by injecting the NetconfController, which is then used to access the NetconfDevice through its URI, and once the device instance is retrieved, its session can be accessed to perform operations like editConfig to modify the device's configuration.

# CCIPS APP
## Creating Application, REST API, and CLI [link](https://wiki.onosproject.org/display/ONOS15/Template+Application+Tutorial)

### Creating App:
```bash
/onos/tools/dev/bin/onos-create-app app org.ccipstest ccipstest-app 1.0-SNAPSHOT org.ccipstest.app

### Adding REST API:
```bash
/onos/tools/dev/bin/onos-create-app cli org.ccipstest ccipstest-app 1.0-SNAPSHOT org.ccipstest.app

### Adding CLI Commands:
```bash
/onos/tools/dev/bin/onos-create-app rest org.ccipstest ccipstest-app 1.0-SNAPSHOT org.ccipstest.app

## Compiling and installing app
tienes que estar en la carpeta que se ha creado 
```bash
mvn clean install
```

```bash
/onos/tools/package/runtime/bin/onos-app localhost install! target/ccipstest-app-1.0-SNAPSHOT.oar
```
## Class Structure Overview    

## Compilation and Testing Workflow
