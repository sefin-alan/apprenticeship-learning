# Introduction to The Cloud

## Key Concepts

- Cloud computing is a method of accessing and storing data via the internet, this differs from traditional computing where data is stored on a local computer or server

- It uses virtualisation to create multiple virtual machines within a single physical machine

- This enables many virtual machines to run on one server and so if one server fails, the overall system remains unaffected so that users are still able to access files and services via the internet

**Benefits**

- Reduced IT costs
- accessbility from any internet-connected device, independant from location or physical servers 
- data backup/redundancy

**Drawbacks**

- Reliance on internet connectivity
- cyber security risks due to data being stored online
- server outages could make systems and services unavailable

### Servers and Data Centers

**In-House IT**

Where a company manages and provides hardware, software, and data storage through its own IT team. They're in control of costs but choices, in terms of setup, can be limited. It can also be difficult to keep up-to-date on developing technology, the ongoing investment is high due to maintenance, and the IT team need to be skilled in all areas of the technology

**Cloud Servcices**

Where another organisation provide these services over the internet, there can be higher costs but this comes with the benefit of having more choice as you can change supplier when you want. This also makes it easier to take advantage of new tech.

**Data Centers**

Data Centers are the means of using cloud computing, they are full of identical hardware which runs services, making it easy to scale up and can store data for multiple user organisations. Organisations outsource important services to specialist 3rd party providers who then invest in the hardware and software. Organisations only pay for services they use making them cost-efficient.

**Benefits of Data Centers**

- No hardware or software costs
- computing services can be ordered on-demand, organisations can order what they need, whenever they need it
- generally fast and upgraded to run latest hardware, therefore often quicker than in-house services
- Managed IT Services mean internal IT team can focus on other responsibilities
- 3rd party providers generally have high security capabilities to prevent data breaches

### The Cloud 'As A Service'

**Infrastructure as a Service (IaaS)**

-  An **IaaS** provides virtualised servers, storage/data, and firewalls/security
- Organisations can use this to recreate IT infrastructure, define networks, have application servers run inside those networks, and installing and configuring application software on those servers
- Organisation has large degree of control over what software is running in the cloud while provider manages hardware provision

IaaS clouds often offer customers access to resources such as:

Multiple operating systems (Windows, Linux, UNIX)
File or object storage
Firewalls
Load balancers
Virtual Local Area Networks (VLANs)
Clustering services
GPU processing (for high processing demands – e.g., computer aided design, games development, etc.)

**Examples of IaaS:** Amazon Web Services (AWS) EC2 and Microsoft Azure

**Platform as a Service (PaaS)**

- A **PaaS** is the means of providing an on-demand environment for developing, testing, delivering and managing software applications, using provider-managed resources
- Organisation has less control over configuration of services but less responsbility for the infrastructure that's running them, increasing their capability to focus instead on adding new services services

**Example:** an organisation needs a database server to capture data from their customer service system. They could use IaaS to create a server and install database management software on it. However, they could also leave this to the cloud provider who can provide and configure the resources, and give the organisation secure access to those resources

**Software as a service (SaaS)**

- A **SaaS** goes the furthest in controlling the cloud services of an organisation, SaaS providers host and manage software applications, underlying infrastructure, and handle any maintenance like software upgrades and security patching.
- The organisation’s only responsibility is for configuring end-user access, and company-specific data and settings. Users access SaaS applications through a user interface and an application programme interface (API) which enables developers to customise and integrate the software with existing data and applications.  

**Examples of SaaS:** Salesforce.com and Microsoft Office 365

**Summary:** When cloud service providers supply infrastructure as a service **(IaaS)**, a resource could refer to a single server. In platform as a service **(PaaS)** a resource could refer to several components working together to provide a single service, and in software as a service **(SaaS)** a resource could be the entire application, or an individual component in that application.

![Diagram of types of cloud computing as a service and the degree of control the user has](<images/Evolution of cloud computing.png>)

### Benefits of Cloud Services

**On-demand services** can mean more server capacity or application user licenses. There’s no waiting for hardware to be ordered, installed, cabled, and configured before it can be used

**Utility pricing** means that an organisation only pays for resources when they use them. This offers economies of scale, as the scalability of the resources is elastic and can be scaled up and down according to demand. This could look like an organisation altering the power and performance of the resources, perhaps through more memory power, or increasing or reducing the number of resources they're using, like servers and user applications. The option to scale resources is important at times when the IT infrastructure takes a heavier amount of traffic than at another time e.g. when an online game is releasing and the demand for it is not accruately known. In this case, the organisation would need to provision their storage database and network capacity to reflect this additional traffic.

**Elasticity** used in the context of cloud computing relates to the amount of choice cloud services provide an organisation to fully customise their IT environment, and then lets them use only the resources they require.

**Big Data** is easier and cheaper to manage in cloud computing, cloud suppliers provide the resources to handle large, complicated data sets and will offer specialised managed Big Data services to run workloads on and schedule activity. These mean organisations can focus on the data processing and not worry about the maintenance or underlying architecture.

### Cloud Deployment Models

There are 4 main cloud deployment models:

- Public Cloud
- Private Cloud
- Community Cloud
- Hybrid Cloud

**Public Cloud** is a cloud run by a provider (like AWS, Azure or Google) that many different customers share over the internet, paying for what they use. The provider owns and looks after all the physical equipment, so customers can build large systems quickly without buying any hardware.

**Key points:**

- Resources can be increased or decreased quickly to match demand.
- Costs are ongoing and paid as you go (OPEX), instead of a large up-front spend on hardware (CAPEX)
- Theoretically limitless resources only limited in practice by budget, account limits and provider capacity.
- No responsibility for managing and maintaining the physical infrastructure as the provider handles it. The customer is still responsible for what they deploy, such as operating systems (in IaaS), applications, data and access.
- Predictable costs as pricing is published and charged per unit of use

**Private Cloud** is a cloud used by one organisation only. It can run in the organisation's own data centre, or on equipment an outside provider reservers for that organisation. The organisation gets full control and can meet strict rules, but also carry the cost and th ework of building and running it.

**Key points:**

- Requires extensive knowledge of datacentre management as the organisation has to run the facility, including power, cooling and maintenance.
- This also means that the organisation has complete control over the environment and the ability to configure to its exact needs
- Higher TCO (total cost of ownership) which is the full cost of owning something over its whole lifetime and in this case includes hardware, licences, staff, power, cooling and maintenance alongside the purchase price

**Example: Bechtel**

- Bechtel is a long-established engineering firm. It looked at young internet companies and asked why it couldn't get networking, storage and computing as cheaply as they could.
- Based on what it learned, it scrapped its old datacentres, built new ones and virtualised to become more agile.
- Its business contracts with customers specified that certain data could not leave Bechtel premises, which ruled out public cloud providers.

**Community Cloud** is a cloud infrastructure that is provisioned for exclusive use by a specific community of custoemrs from organisations that have shared concerns.

**Key points:**

- Restricted to a single industry/community, such as financial services or airlines
- Allows collating of resources, such as servers, in a single location
- Additional security by not using public internet connections

**Example: NYSE Euronext**

- NYSE Euronext's customers (stock traders and investors) needed to share data, but due to **latency**, they needed their servers to be physically located at the exchange. Traders could be in trouble if they decide to buy and then the price changes while the command to do so is travelling across the network.
- For security reasons, a public internet-connected cloud would have been untenable.
- They created a community cloud for the financial market, meeting the needs of their customers.

**Hybrid Cloud** is a cloud infrastructure that is made up of two or more distinct cloud infrastructures (private, community, or public) that remain unique entities but are bound together by standardised or proprietary technology that enables data and application portability (e.g. **cloud bursting** for load balancing between clouds).

**Cloud bursting:** Workloads normally run in one cloud (e.g. private), and overflow into another (e.g. public) when demand is high. Organisations use it to keep sensitive data or older systems where they are, while using the public cloud for extra capacity or moving to the cloud gradually.

**Key points:**

- It is popular among older companies, which had the huge majority of their infrastructure on premises and wanted to migrate to the cloud.
- They can slowly integrate at their own pace and migrate software and services to the cloud, while testing different providers for suitability. There are no fixed deadlines, because the current infrastructure need not be modified.
- To migrate, many products and services may need to be restructured to be as **decoupled** (made of independent parts) and scalable as possible, in order to leverage the benefits of the cloud.
- Financial sectors and banks typically retain a lot of their data in-house, but leverage the cloud to make their applications scalable, without compromising their data or failing to comply with industry legislation.

**Example: Zynga**

- Zynga was forced to migrate to the cloud in 2009. It initially used the public cloud, but eventually brought much of its resources back in-house.
- The principal advantage of the second step was that the in-house cloud could provide resources particularly suitable to its workloads, as opposed to the more generic resources of a public cloud.
- It then used a hybrid cloud, mostly private but cloud-bursting into the public cloud as required (e.g. when a new game was launched). 
- It adopted a cloud management tool from RightScale, which allowrf it to manage its hybrid cloud from a single interface.

**Comparison**

| | Public | Private | Community | Hybrid |
|---|---|---|---|---|
| Used by | Many customers | One organisation | A group with shared concerns | One organisation, across two or more clouds |
| Run by | The provider | The organisation or a provider reserving resources | Members, a third party, or both | Each cloud keeps its own owner |
| Cost | OPEX (pay as you go) | Higher TCO, mostly CAPEX | Shared across the community | A mix |
| Scalability | Rapid | Limited by owned hardware | Limited by the community's resources | Can burst into the public cloud |
| Best suited to | General use, rapid scaling | Full control and strict data location | Common industry rules | Gradual migration, sensitive data plus scalable apps |
| Main drawback | Less control | Cost and expertise | Restricted to the community | More complexity to manage |

### Benefits of Cloud Services

**Accessibility**

- End users can access documents from anywhere with an internet connection

**Durability**

- This refers to the long-term protection of data, ensuring that it remains unchanged and recoverable from the moment it is stored

- Higher levels of durability are achievable by storing data multiple times within a chosen datacentre

**Storage options - Speed of access

Cloud providers offer different storage options for storing data, often referred to as hot, cold, and archive/glacial storage

'Hot' storage is where data is stored that is expected to be accessed on a regular basis - the cost of storing the data is higher, but there is generally no additional cost for accessing the data.

'Cool' storage is where data is stored that is expected to be accessed around once a month - the cost for storing is reduced, but there will be an additional cost for accessing the data.

'Archived/Glacial' storage is where data is stored that is expected to be accessed less than once a year - the cost of storing is minimal, but the cost of retrieving is data is made accessible

**Security**

Cloud providers allow for data to be stored only in a given region or country, offering guarantees that while the data is at rest, it will never be stored outside of the given location. There are also options for controlling the level of security applied to the data whilst it is at rest or in transit. This could be in the form of the customer managing their encryption keys or the provider themselves managing this.