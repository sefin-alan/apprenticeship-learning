# Components of a system

## Key Concepts

- **Client Devices** are the devices used by the end user to interact with a system
- There are 4 main components of a system: Input, Processing, Storage, and Output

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

- High availability/Failover: This set of servers includes redundant nodes/spare capacity that can take the place of a node that has stopped functioning thus helping to ensure that even if some hardware fails, the service can still stay operational. This is done via a heartbeat signal which is exchanged at regular intervals between the cluster components and so if a device fails to send this signal consecutively for a set number of times, it will be marked as a failed node and the other devices will take over the processing of the network data.

- Load balancing: This is the process of linking a number of servers together to share a workload while a load balancer distributes requests among them. They appear as a single server which allows a user to only need to connect to one shared address or name. This provides a better end-user experience as performance is increased by sharing the workload between multiple servers and availability is strengthened by the load balancer which uses health checks to stop traffic being sent to a failed server.

![Diagram showing where load balancers fit in the structure of a service](<images/Load balancing.png>)

- Computation Clustering: Computational clusters are where many servers combine their processing power to work on one large task. The job is split into parts that are processed in parallel and the results are combined, so that it finishes much faster than on a single server. This is useful for large organisations that need to perform trillions of calculations quickly such as engineering companies who need to model 3D prototypes, or statistical organisations that need to scour millions of data sets to draw correlations.

A single cluster can combine more than one goal but this would only be done with the needs and capabilities of the organisation in mind.

### Virtual Servers

Virtualisation is a technology that lets you separate software from the hardware it runs on.

Most operating systems are tied to the hardware on which they are installed. Virtualisation circumvents this by placing a layer between the physical hardware and the software that runs on it. This layer is called a hypervisor. A hypervisor lets you create virtual hardware partitions, virtual machines, onto which you can install an operating system. Containers like Docker and Kubernetes share the host's operating system kernel instead of each running their own OS on virtual hardware. They're lighter than VMs, and they're isolated by the OS, not by a hypervisor.

### Selecting Server Hardware and Software

The IT needs of an organisation influence the hardware and software chosen for its servers. The two cannot be considered in isolation, as the hardware must be compatible with the software and vice versa.

Key considerations for **hardware**:

A choice in one area often impacts the others.

**Computational power**

- The processing capability of the server, mainly the CPU (number of cores and speed) and RAM. It must match the workload the server will run, including any virtual machines.

**Network attachments and capacity**

- Use more than one network connection to provide reliability through redundancy. If external connections are key to the architecture, use diverse telecom providers.

**Storage** 

Could be a Storage Area Network (SAN) or Network Attached Storage (NAS), optimised for speed of access or remote access. The servers need network adapters that are compatible with the storage array's specifications. The concept of SANs and NAS will be explored further [below](#storage).

**Server density** 

- Increasing resource capacity usually means increasing server density. This results in either fewer physical servers or a larger facility to host them.
  - **Data centre limits:** A data centre can be limited by physical space, power and cooling, so the number of hosts that can be installed is an important consideration.
  - **Blade servers:** These have a smaller footprint and multiple CPUs, so they take up less space in the data centre and are generally used by medium to large enterprises.

**Expandability**

- The ability to add resources such as storage, memory and network connections later. Blade servers often have limited storage, networking capacity and expandability, which is the drawback of their compact design.

**Cost** 

- The purchase price of the hardware plus running costs such as power and cooling. Choices in the other areas affect it, for example more capacity or redundancy costs more.

**Software** selection covers three areas:

- Operating system (OS) and hypervisor
- OS and hypervisor capabilities
- Supplemental components

The choice of OS and hypervisor affects the resources available to the server and to any virtual machines. The storage provided to the server must also be compatible with the chosen OS and hypervisor.

Key considerations for **software**:

**Cost**

- Operating systems such as Windows and hypervisors such as VMware have licensing costs, often based on the specification of the server.

**Support**

- Servers must always be available, so management tools are needed to monitor that they are operating properly. Staff also need the skills to support the OS, hypervisor and associated networking.

**Scale and Performance**

- Servers must be able to scale to meet future performance requirements

**Security**

- The design must allow for regular OS updates and application patches to be installed in a timely manner.

**Supplemental components** must also be supported by the OS and hypervisor. These include:

**Networking hardware and software**

- The physical equipment (network cards, switches, routers, firewalls, cabling) and the software that runs it (drivers, virtual switches, firewall software). The server's OS needs working drivers for its network cards, and the hypervisor needs to support the virtual switches that connect VMs to the physical network. If the OS or hypervisor doesn't support a given network card, it may not work or may perform poorly.

**Network redundancy protocols**

- Protocols that keep the network running if a link or device fails. The OS and hypervisor must support the protocols in use for the redundancy to work.

**Storage solutions**

- The storage systems the servers use, such as a SAN or NAS, plus the connection methods and software (Fibre Channel, iSCSI, multipath drivers). The OS and hypervisor must support the storage's protocols and file systems. For example, a hypervisor needs to be able to store VMs on the chosen storage, and the OS needs the right drivers to connect to it.

**Management software**

- The tools used to monitor, update and manage the servers (monitoring, patching, remote management and logging tools). These must be compatible with the OS and hypervisor, otherwise they can't see or control what's running on them. Examples of these, respectively, are SolarWinds, Intune, RDP and Event Viewer.

## Server Power Supply

### Estimating power demand

Estimating power demand is a big challenge for data centre designers. It is easier for smaller installation but there is generally no absolute answer asdifferent servers have different power supply requirements.

- The Power Supply (PSU) Converts Alternating Current (AC) power into the various Direct Current (DC) voltages that server components need.
- Efficiency of this is typically quoted as 65% to 85% for older units, modern high-efficiency units can exceed 90%. 
- The lost energy becomes **waste heat**, which the cooling system must reduce. A 1 kW power supply may generate about 300 W of waste heat. Blade servers can consume more than 14 kW per rack.
- Efficiency also drops when a power supply is lightly loaded. With redundant power supplies sharing the load, best-case utilisation is below 50% each, which is in the less efficient range.

Key Considerations for Power:

- Which electrical circuits to bring to each rack
- The number and type of outlets on the rackmount power distribution units (PDUs)
- The features needed in the PDUs
- Remote management of power distribution

An **Uninterruptible Power Supply (UPS)** is a must in any server environment, though not exclusive to servers. It is essentially a large bank of batteries placed between the incoming mains power and the attached devices.

- Backup power takes over when the mains fails. How long it lasts depends on its size, from 3 or 4 minutes to 3 or 4 hours. This gives administrators time to perform an **orderly shutdown** and avoid data loss
- Orderly shutdowns are where the system is closed down properly, saving data and stopping services, instead of power being cut suddenly.
- Some UPS systems also use current suppressors to suppress power surges, protecting equipment.
- Some also inform administrators of unusual power dips or spikes, so faults can be investigated.

The UPS can be one of three types:

| Type | How it works | Switchover delay | Typical use |
|---|---|---|---|
| Double conversion/Online | Incoming AC is converted to DC (keeping the batteries charged) and back to AC to power the devices. The batteries are always in the circuit. | None | Corporate and data centre |
| Line interactive | Works the same as a double conversion UPS, but monitors the quality of power passing through. Boosts the voltage in a brown-out, reduces it in a surge, and switches to battery in an outage. | Very short | Small to mid-size business |
| Standby/Offline | Keeps the batteries charged, and passes mains power directly to the devices. Sensors detect a voltage drop and switch to battery. | Momentary, which can affect sensitive equipment | Home or small office |

## Server Performance and Maintenance

### Hardware bottlenecks

The hardware must satisfy the expected performance goals, and it's important to understand the role the server will play. A **bottleneck** is the slowest part, which limits the whole system. Hardware issues include:

- Insufficient processing ability​
- Insufficient memory (Cache and RAM)​
- Slow storage access​ (If the disks can't read or write fast enough)
- Slow bus speeds​ (The bus is the pathway carrying data between components)
- Insufficient network access​

### Software and configuration

- Server applications often need specific configuration options, which can interfere with other applications on the same server.
- Antivirus and other security software slow file access, because files are scanned before use.
- If a server has too many roles (file server, web server, DNS and so on), each role affects the overall performance.

### Network issues

- Delay (latency) refers to how long a packet takes to cross the network. In a reliable protocol, where the receiver acknowledges data, it can be measured as **round-trip time**.
- Packet loss is where intermediary devices lose packets due to errors, an overloaded network, or intentional discarding to enforce a service level.
- In a reliable protocol, lost packets are resent. This causes two delays, the time to resend the data, and the wait until the data is received in the correct order before it passes up the protocol stack.
- **Throughput is the amount of traffic the network can carry, usually measured in a unit such as kilobits per second. Essentially, throughput is the number of lanes on a highway, and delay (latency) is its speed limit.

### Monitoring and baselines

Performance and resource monitoring is needed to make sure servers run efficiently.

- A **baseline** records normal performance. Performance logs are an easy way to establish one. They're collected by an internal system monitor and analysed with an application, even something as simple as Excel. Performance monitoring tools can be used to monitor in real time or to review historical data.

Baseline information is used for:
  - Capacity planning
  - Trend analysis to predict future usage
  - Optimisation
  - Determining the causes of performance changes
  - Troubleshooting

### Server maintenance

Hardware parts can fail and software can develop issues. Without a maintenance plan, a server can fail, causing:

- Client frustration
- Employee frustration
- Missed deadlines
- Missed or delayed communications
- Lost productivity
- Lost revenue or sales

A **server maintenance plan** is a specific list of scheduled maintenance that must occur to maintain both the warranty and the performance of the equipment. It has three primary aspects:

**Scheduled maintenance**

- Regular backups of data, refreshing key programs, and running diagnostic programs. This is done by technical staff trained in the OS and applications on the server
- The server usually has to be removed from the production environment, so the work is scheduled outside normal business hours.

**Application of patches**

- The process of applying patches is usually as follows: back up the data, take the server offline, apply the patch, test the functionality, then return the server to production.
- In a cluster, nodes can be patched one at a time without taking the service offline.

**Overall system maintenance**

- Frequency of this varies but should incldue non-software tasks such as power supply checks, hardware replacement and tape drive cleaning.
- Often scheduled around long weekends, when demand is expected to drop.

## Storage

Storage can be split into 3 main solutions:

- Direct Attached Storage (DAS)
- Network Attached Storage (NAS)
- Storage Area Network (SAN)

### Direct Attached Storage (DAS)

**DAS** is where storage is attached directly to a single computer, with no network involved. Examples include: internal drives, external drives, and USB storage.

- It is simple and cheap, and is fine for things like a server's boot disk or a standalone device.

- Data held only on one device is at risk, because if the device is lost, stolen or fails, the data goes with it. For this reason, in a modern office the only devices usually storing data locally are laptops or other portable devices.

- These devices typically have software installed that automatically transfers data to the network as soon as they are connected (e.g. OneDrive), so the data is backed up as soon as possible.

### Network Attached Storage (NAS) 

**NAS** places storage directly on the network meaning that it sits on the network as a standalone device like a printer or any other device. It can be accessed by other devices via the switch.

- A NAS has its own IP address, which allows it to be placed directly on the network and accessed by other machines.

- A NAS does not need a full general-purpose server operating system. It is often configured over the network by administrators using stripped-down systems such as NASLite and NexentaStor.

- Other servers do not have to dedicate processing time to storage, so they can respond better to client requests while the NAS deals with the storage directly. However, storage traffic still uses the network.

- Overall performance is affected by the amount of network traffic, the processing capabilities of attached devices, the amount of available RAM and other hardware attributes.

- Expandability is often limited. Many NAS devices are not easily upgradeable, so when maximum capacity is approaching, the only option may be to buy a new device. Bigger drives and more memory are often not possible.

### Storage Area Network (SAN)

A **SAN** makes storage mechanisms, such as RAID arrays and tape libraries, available over a dedicated network so that they appear as directly attached to the host operating system(s). The storage is a large pool of block-level storage shared by multiple systems, usually divided into volumes (LUNs) that are presented to specific servers but can also be shared with several servers if a cluster-aware file system is used.

- A SAN does not offer file system support. It is left to the host operating system to decide the file and directory structure as the SAN only sees blocks of data as opposed to files or folders. Thus, if several servers wrote to the same volume using a file system not designed for sharing, data corruption could occur. Most operating systems see a SAN as a series of virtual hard drives, so they create and maintain the file structure themselves.

The key difference between NAS and SAN, is that in a NAS, the storage device manages the file system, and you ask it for files. With a SAN, the host manages the file system, and the storage just provides the raw disk space

Some benefits of SANs are:

- Administration of the storage is easier and more flexible.
- Data can be moved virtually instead of physically.
- Faulty servers can be replaced easily without reducing the overall capacity of the network.
- More resilient disaster recovery options, and better data security and integrity.
- Suited to demanding workloads such as databases, virtual machines and networks that transfer large media files (movies, pictures and sound).

**Hybrid SAN-NAS** systems exist where network administrators use **NAS heads** to interface between the SAN and the rest of the network. A NAS head is effectively the NAS controller, with no storage attached to it. It intercepts data to and from the SAN to control file and directory structure more effectively.

### Comparison

| | DAS | NAS | SAN |
|---|---|---|---|
| Connection | Directly to one computer | Over the normal network | Dedicated high-speed storage network |
| Access level | Block | File (SMB/NFS) | Block |
| File system managed by | The computer | The NAS | The host OS |
| Typical use | Single device or server | File sharing and backups | Databases, VMs, high-performance workloads |

### RAID (Redundant Array of Independent/Inexpensive Disks)

RAID is an umbrella term for data storage schemes that divide and replicate data among multiple hard disk drives.

Losing stored data can be catastrophic for an organisation and its end users, it can cause problems such as loss of orders, loss of customer confidence, financial penalties, and competitive disadvantage.

Electronically stored data can become corrupt, and the devices holding it can fail, making the data inaccessible. Organisations therefore need a good backup and disaster recovery policy, including:

- Daily (or even live) backups of critical data
- Regular disk management processes, such as stress testing and performance diagnostics

Disk failures are hard to predict even with the best processes, so techniques like RAID are used to reduce the impact of a failure.

**RAID** protects against a disk failing, but can't protect against accidental deletion, corruption, ransomware or a disaster that destroys the whole array. It combines physical hard disks into a single logical unit, using either hardware or software.

**Hardware RAID:** Uses special hardware, and presents itself to the attached system as a single hard drive. The operating system is unaware of the technical aspects.

**Software RAID:** Typically implemented in the operating system, which presents the RAID drive as a single drive to applications.

**Key concepts**

Mirroring: Copying data to more than one disk.

Striping: Splitting data across more than one disk.

Error correction: Redundant data (parity) is stored so that problems can be detected and possibly fixed. The data blocks in a stripe are combined (using XOR) to produce a parity block. If a block goes missing, for example when a disk fails, it can be recalculated from the remaining blocks and the parity block. If the stored parity no longer matches the data, this shows that a problem exists, although basic parity can't identify which block is wrong.

Different RAID levels use one or more of these techniques, depending on the system requirements. The main aims are to improve reliability (important for critical data such as a database of customer orders) or to improve speed.

Some RAID systems keep working through a failure. Disks can be hot swapped and the data recovered automatically while the system keeps running. Others must be shut down while the data is recovered. RAID is often used in high availability systems, where it is important that the system keeps running as much of the time as possible.

### RAID levels

RAID comes in several levels (traditionally levels 0 to 6), but only three are typically found in the workplace: levels 0, 1 and 5.

RAID 0: Striping without parity

![Diagram of RAID 0 Structure](images/RAID0.png)

- Data is split into blocks and striped across multiple disks.
- Reads and writes are fast, because data can be handled by several disks at the same time.
- It has **no redundancy**. If one drive fails, the entire array fails, because part of the data is missing. The only recovery is from a backup.
- Typically only used where speed matters more than protecting the data.

RAID 1: Mirroring

![Diagram of RAID 1 Structure](images/RAID1.png)

- All data on one drive is duplicated on a second drive, so if either drive fails, no data is lost.
- A good entry-level redundant system.
- The cost per megabyte is twice that of a single drive, because two drives are needed to store the same data (50% usable capacity).

RAID 5: Striping with parity

![Diagram of RAID 5 Structure](images/RAID5.png)

- Combines three or more disks and protects against the loss of any one disk.
- Data is striped across multiple disks, so reads are fast.
- Has been one of the most common types found in industry. For very large disks, RAID 10 is often preferred, as long rebuild times increase the risk of a second failure.
- Parity information is stored so that if a block is lost, it can be reconstructed from the parity block and the remaining blocks in the same stripe, using XOR. The XOR rule compares bits in the same position across the blocks: if two bits differ, the result is 1, and if they match, it is 0.

**Example: Creating a parity block**

Take A = 1010, B = 0110 and C = 0011:

B         0 1 1 0
C         0 0 1 1
          -------
B XOR C   0 1 0 1

B XOR C   0 1 0 1
A         1 0 1 0
          -------
Parity    1 1 1 1

Each stripe has its own parity block, calculated from that stripe's blocks only, and stored on a different disk each time.

RAID 10 (1+0): Mirroring and striping

![Diagram of RAID 10 Structure](images/RAID10.png)

- Combines four or more disks into mirrored pairs, then stripes blocks across the pairs. It benefits from the fault tolerance of RAID 1 and the speed of RAID 0.
- Each block is written to both disks in a pair, so each pair holds an exact copy of its data.
- Like RAID 0, blocks are striped across the pairs, so reads and writes are fast. Unlike RAID 5, there is no parity to calculate, so rebuilds will also be quicker. 
- Only 50% of the disk space is usable, like RAID 1, so it costs more per megabyte than RAID 5.
- Often chosen for databases and other workloads that need both speed and reliability, and for very large disks where RAID 5 rebuild times are a risk.