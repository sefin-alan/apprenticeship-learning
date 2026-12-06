## Applications Delivery

A **thin client** is an end-user device that has very little software installed

A **fat client** is an end-user device that has a lot of software installed

**Virtualisation**

A hypervisor is used to run multiple operating systems on one computer. A hypervisor is a piece of software, firmware, or hardware that creates and runs virtual machines.

There are 2 types of hypervisors

![Diagram of the structure of both hypervisor types](<images/Hypervisor Type.png>)

1. Type 1 (native) hypervisors run directly on host hardware to control hardware and manage guest operating systems. These are also called bare metal hypervisors

2. Type 2 (hosted) hypervisors run inside a conventional operating system. The host OS is level 1, the hypervisor is level 2, the guest VMs are level 3.

A computer running one or more virtual machines is referred to as a **host machine**, with each virtual machine being a **guest machine**. The hypervisor presents the guest operating systems with a virtual operating platform and manages the execution of the guest operating systems.

### How applications are delivered to fat clients

A **fat client** uses its own local hardware resources, such as the processor (CPU), memory (RAM), and storage, to run applications. Software is installed directly on the device, allowing applications to operate independently without requiring a constant network or Internet connection. Application data and files are also stored locally on the device, enabling users to continue working even when offline.

The benefits of this are:

- Offline working
- Fewer server requirements
- Better performance

The drawbacks of this are:

- No data backup
- High up-front costs
- Difficult to install and maintain apps unless the organisation has a deployment tool like Microsoft Intune

**Thin clients** have limited processing power, memory, and storage, so they are not designed to run applications locally. Instead, applications are hosted on a central server or in the cloud and accessed over a network. The server performs most of the processing, while the thin client is mainly responsible for displaying the application and sending user input, such as keyboard and mouse actions.

The benefits of this are:

- More secure as applications and data are stored centrally rather than on individual devices.
- Lower power consumption due to their reduced hardware requirements.
- Lower hardware costs because thin clients require less powerful components.
- Easier central management since applications, updates, and security settings can be deployed from a single server rather than configured on every device.

The drawbacks of this are:

- Dependency on a network or internet connection as if the connection fails, users may be unable to access applications or data.

- Performance can be affected by network speed and latency, making applications feel slower than those running on a local device.

- Network congestion can reduce performance. If many users are accessing applications simultaneously, insufficient bandwidth may lead to delays or lag.