# Components of a system

## Key Concepts

- **Client Devices** are the devices used by the end user to interact with a system
- There are 4 main components of a system: Input, Processing, Storage, and Output
- 

**Input**

- Input components are things like keyboards, mice, scanners, and webcams
- They allow for the input of data to the system for processing

**Processing***

- Examples of Processing components include CPUs and GPUs 
- They perform some form of computation of the input

**Storage**

- Examples include RAM (Random Access Memory), ROM (Read Only Memory), SSDs, USB
- These store data either before, during, or after processing

**Output**
 
- Output components are things like monitors, printers, and speakers
- These allow for the output of processed data

## Motherboards

**Motherboards** link all of these together to form a working computer system. Most motherboards come with a basic set of on-board networking, graphics, and sound capabilities and offer the ability to connect peripherals such as mice, keyboards, printers, speakers, etc. via a set of rear-facing ports. 

Any devices that aren't a part of the motherboard are classed as **peripherals** and are connected to the motherboard via a port or a set of internal connectors

Devices such as storage drives (Hard-drives, CD-ROMs) will typically connect via a cable to a specific set of pins on a motherboard

ATX and Mini-ITX motherboards can be enhanced with the use of expansion cards which fit directly onto expansion slots on a motherboard and provide their own set of processors that have greater powers relative to the built-in processors. They also offer their own set of rear-facing ports for connecting peripheral devices for example. 

## CPU

The Central Processing Unit (CPU) is the brains of a computer. It carries out the mathematical processing, the execution of program instruction code, and the control of the input and output functions for the peripheral devices.

A multi-core processor is one where more than one processing unit is installed into a single chip package, and the cores can work in sync on one activity or be set to run different activities at the same time. The speed at which a processor can work is directly related to its clock speed and the amount of memory it has.

## Memory

A computer has different types of memory: ROM, RAM, and cache, which all store data for various functions.

### ROM

**ROM** stores data even when the computer is switched off and cannot usually be overwritten The BIOS (Basic input/output system) is an example of ROM in a computer. This chip stores the basic configuration data for the pc even when it is switched off, this is referred to as non-volatile memory.

### RAM

**RAM** is the primary memory store for the processor and holds all the code currently in use by the computer, along with any data that needs to be processed. It is classed as volatile as it needs to have a constant supply of electricity to energise the transistors that are used to store the data. While the speed of RAM is high, it cannot match the speeds at which processors operate.

### Cache

**Cache** acts as a high speed, temporary store for data being processed by the CPU. When a processor executes a program, the data will be retrieved from the hard drive storage and placed into RAM. The first set of instructions will be passed straight to the CPU for processing, whilst the second set of instructions will be placed into cache. This means that the instant the processor asks for the second set, it is immediately available which therefore means that CPU is spending as much time as possible processing data, as opposed to waiting for data to be loaded or unloaded.

**Storing Data** 

Data in RAM is in danger of being lost if power is removed from the system, which is why a method of storing data in a more permanent form is so important

Some types of storage solutions are hard disks, CD-ROMs, DVDs, and USB storage.

SoC (System-on-a-chip) are devices that incorporate all the basic functions of a pc on a single chip:

- A CPU performs the traditional processes of a regular computer.

- Memory, including ROM, RAM, and flash memory, is integrated in to the SoC rather than as a separate component on the motherboard.

- The system clock is also built onto the SoC and handles the same functions as a normal system clock to ensure timings are kept.

- Controllers for interfaces such as USB, Thunderbolt, and Ethernet are also included on the SoC.

## Device Drivers

This is a software program that gives instructions to an operating system on how to communicate with an installed peripheral device.

- Most operating systems come with a set of basic drivers, but in most cases these drivers only allow for a minimum level of compatibility

- Manufacturers of peripherals usually supply their own drivers which when installed, allow for full compatibility with the peripheral

- The device driver informs the operating system of any system requirements the peripheral may have, as well as supplying any user interfaces that allow the user to configure the peripheral

It is important to take care in the installation of drivers, since they can dictate how an operating system works therefore only trusted or signed drivers should be installed. This also means that users should runs periodic check to ensure that their drivers are not up-to-date and at risk of hacking.

## Operating System

- An operating system's main function is to coordinate the hardware (memory, processors) and software

- It does this by controlling how hardware functions, and executing requests from applications and the user of the device, altogether making it easier for users to use a device, as it essentially acts as a translator, translating the user's input into binary

- A common feature of modern operating systems is a graphical user interface (GUI) that uses graphics and text to allow a user to interact with the OS i.e. the icons and buttons displayed on the screen

**Unix** is a pioneer OS developed by AT&T who licensed the source code to various organisations that developed their own versions. Many systems used today such as macOS are descendants of Unix and are therefore classed as Unix systems.

Unix operating systems are now mainly used on web servers, mainframes, and supercomputers because of the operating system’s stability and reliability.

**Linux** is an open-source operating system which is highly customisable. It contrasts with operating systems like Windows or macOS that are proprietary and have limited ability to modify the way they work 

Different versions of Linux have been created by different people and organisations. These versions are known as distributions. Some popular Linux distributions are Ubuntu, Red Hat, Linux Mint, and Debian.

## Servers

There are 2 main types of server infrastructure, on premises and cloud.

**On-premises** refers to serverst that run on a local area network (LAN), in the same physical location as the other devices in the network. The cost of maintaining them can be high as they require dedicated equipment, staff, and occasional upgrades to ensure they are secure.

**Cloud** servers are ones that are maintained by a cloud provider elsewhere, this makes the start-up cost relatively cheaper as the cloud provider is responsible for the equipment and staff investment. The costs can gradually become higher, as cloud providers typically meter service and bill on usage.

### Server Hardware

**Tower Servers** look similar to upright desktop computers and contain all the components required to run. They are cheaper and easier to manage compared to other server types, but offer less scaabilty and take up more space. They are a good option for smaller organisations that only need simple server capabilities.

**Rack Servers** are rectangular servers that fit onto vertical wall-mounted racks. They also contain all the components required to run and are easier to manage as the rack structure allows for efficient installation and removal. They can be useful for small or large organisations that need servers that are easy to manage and scale.

**Blade Servers** look similar to tower servers but only contain the cpu, memory, networking connection components, the other components are stored in the server chassis. This means that blade servers are smaller and can be orientated vertically in a server rack to fit a greater number of servers in a given space compared to rack servers. Organisations can benefit from using them as they consume less power, are easy to switch out and replace, require few cables, and offer greater processing power in relation to the space they take up.

**Mainframe servers** are a set of large and powerful computers which are capable of handling and processing large amounts of data quickly. They are measured in millions of instructions per second (MIPS) as they are built to be reliable for large-scale transaction processing. Transactions in this context, can refer to disk read/writes, operating system calls, or some form of data transfer from one subsytem to another. The mean time between faults (MTBF) is also recorded for these transactions and are listed in years. Mainframe computers are used in large organisations such as banks, government departments, and large corporations due to the need of such large-scale transactions constantly taking place.

### Clustering

A cluster is a group of linked computers also known as **nodes** that work together as a single system. Server clustering can be optimised for 3 different goals:

- High availability/Failover: This set of servers includes redundant nodes/spare capacity that can take the place of a node that has stopped functioning thus helping to ensure that even if some hardware fails, the service can still stay operational. This is done via a heartbeat signal which is exchanged at regular intervals between the cluster components and so if a device fails to send this signal consecutively for a set number of times, it will be marked as a failed node and the other devices will take over the processing of the network data. The concept of how the devices take over this workload will be elaborated on further later on down this page.

- Load balancing: This is the process of linking a number of servers together to share a workload while a load balancer distributes requests among them. They appear as a single server which allows a user to only need to connect to one shared address or name. This provides a better end-user experience as performance is increased by sharing the workload between multiple servers and availability is strengthened by the load balancer which uses health checks to stop traffic being sent to a failed server.

![Diagram showing where load balancers fit in the structure of a service](<images/Load balancing.png>)

- Computation Clustering: Computational clusters are where many servers combine their processing power to work on one large task. The job is split into parts that are processed in parallel and the results are combined, so that it finishes much faster than on a single server. This is useful for large organisations that need to perform trillions of calculations quickly such as engineering companies who need to model 3D prototypes, or statistical organisations that need to scour millions of data sets to draw correlations.

A single cluster can combine more than one goal but this would only be done with the needs and capabilities of the organisation in mind.