# MassProspecting Architecture

MassProspecting has 3 keys components:

1. the **master** node,
2. the **slave** nodes, and
3. the **worker** nodes.

The picture below shows the stack running on each one of them, and the communication between them too.

![MassProspecting Architecture](../assets/architecture-1.png)

## 1. Master Node

The **master node** is the main server where users sign up, log in, and access the platform. There is only one master node running at any time. The master node performs several key functions:

- Hosts user accounts for the platform.
- Manages security, including login, logout, password reset, and recovery.
- Manages **sub-accounts** hosted on **slave servers** (explained below).
- Manages the **profiles** and allocate each one to one specific **sub-account**. 

The profiles are social accounts, email accounts, or any kind 3rd-party service that you may want to connect for your workflow.

The master node runs a [my.saas](https://github.com/vymeco/my.saas) platform with the following extensions:

- [mass.commons](https://github.com/vymeco/mass.commons)
- [mass.account](https://github.com/vymeco/mass.account)
- [monitoring](https://github.com/vymeco/monitoring)

Users can create **sub-accounts** that are hosted on **slave nodes**.

## 2. Slave Nodes

The **slave nodes** are servers where sub-accounts are hosted. There can be one or more slave nodes running at any given time. A sub-account is used for:

- **White-labeling**: Creating a sub-account for each client of a user.
- **Cost Control**: Creating sub-accounts for different sectors within an organization.

Sub-accounts allow custom domains with the user's brand, and users can grant access to their clients.

The slave nodes also run a [my.saas](https://github.com/vymeco/my.saas) platform with the following extensions:

- [mass.commons](https://github.com/vymeco/mass.commons)
- [mass.subaccount](https://github.com/vymeco/mass.subaccount)

Communication between the **master** and **slave** nodes is done via APIs.

## 3. Worker Nodes

The **worker nodes** handle tasks for each profile assigned to them, such as:

- Scraping the web,
- Sending **LinkedIn** or **Facebook** messages,
- Running **email verification** or **MTA outreach** processes.

Profiles are executed by the [mass.sdk](https://github.com/vymeco/mass.sdk). 

Communication between the mass.sdk and slave nodes is done via APIs.
