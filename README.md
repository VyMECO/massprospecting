<img src="./assets/logo.svg" alt="MassProspecting Logo" width="300">

### TL;DR

An AI-workflow automation platform to build **scraping** and **outreach systems**.

### What is MassProspecting?

MassProspecting is a powerful workflow automation platform that combines API integrations with browser-based automation (RPA) to connect and orchestrate virtually any **scraping** and **outreach task**.

Unlike traditional platforms such as n8n —which require external services or custom scripts to handle browser automation— MassProspecting combines API integrations and built-in browser-based automation (RPA) in a single platform, allowing you to automate websites and web applications even when no API is available.

### Version

| Component | Version | Issues | Licence | Last commit |
| --- | --- | --- | --- | --- |
| [mass.commons](https://github.com/vymeco/mass.commons) | ![tag](https://img.shields.io/github/v/tag/vymeco/mass.commons) | ![issues](https://img.shields.io/github/issues/vymeco/mass.commons) | ![license](https://img.shields.io/github/license/vymeco/mass.commons) | ![last commit](https://img.shields.io/github/last-commit/vymeco/mass.commons) |
| [mass.account](https://github.com/vymeco/mass.account) | ![tag](https://img.shields.io/github/v/tag/vymeco/mass.account) | ![issues](https://img.shields.io/github/issues/vymeco/mass.account) | ![license](https://img.shields.io/github/license/vymeco/mass.account) | ![last commit](https://img.shields.io/github/last-commit/vymeco/mass.account) |
| [monitoring](https://github.com/vymeco/monitoring) | ![tag](https://img.shields.io/github/v/tag/vymeco/monitoring) | ![issues](https://img.shields.io/github/issues/vymeco/monitoring) | ![license](https://img.shields.io/github/license/vymeco/monitoring) | ![last commit](https://img.shields.io/github/last-commit/vymeco/monitoring) |
| [mass.subaccount](https://github.com/vymeco/mass.subaccount) | ![tag](https://img.shields.io/github/v/tag/vymeco/mass.subaccount) | ![issues](https://img.shields.io/github/issues/vymeco/mass.subaccount) | ![license](https://img.shields.io/github/license/vymeco/mass.subaccount) | ![last commit](https://img.shields.io/github/last-commit/vymeco/mass.subaccount) |
| [mass.sdk](https://github.com/vymeco/mass.sdk) | ![tag](https://img.shields.io/github/v/tag/vymeco/mass.sdk) | ![issues](https://img.shields.io/github/issues/vymeco/mass.sdk) | ![license](https://img.shields.io/github/license/vymeco/mass.sdk) | ![last commit](https://img.shields.io/github/last-commit/vymeco/mass.sdk) |
| [mass.client](https://github.com/vymeco/mass.client) | ![tag](https://img.shields.io/github/v/tag/vymeco/mass.client) | ![issues](https://img.shields.io/github/issues/vymeco/mass.client) | ![license](https://img.shields.io/github/license/vymeco/mass.client) | ![last commit](https://img.shields.io/github/last-commit/vymeco/mass.client) |

### Dependencies

Since MassProspecting is a **My.SaaS**-based platform, you may want to read the [My.SaaS documentation](https://github.com/vymeco/my.saas) before continue.

Deployment of MassProspecting (even if it is a local-deployment or on-premise) is managed by **BlackOps**, so you may want to read the [BlackOps documentation](https://github.com/vymeco/blackops).

To save costs on AWS/S3 or similar services, we have developed our own **My.S3**, so you may want to read the [My.S3 documentation](https://github.com/VyMECO/my.s3).

### Installation

- [MassProspecting Architecture](../main/docs/001-massprospecting-architecture.md)
- [Local Deployment](../main/docs/002-local-deployment.md)
- [On-Premise Deployment](../main/docs/003-on-premise-deployment.md)
- [List of Processes](../main/docs/004-list-of-processes.md)
- [Workers Tunneling](../main/docs/005-workers-tunneling.md)
- [Storage Nodes](../main/docs/006-storage-nodes.md)
- [LLM Nodes](../main/docs/007-LLM-nodes.md)

### Getting Started

- [Connect to API](../main/docs/101-connect-to-api.md)
- [Seed Configuration](../main/docs/102-seed-configuration.md)
- [Seed Resources](../main/docs/103-seed-resources.md)

### Servers 

- Servers Allocation
- Orders Deployment
- Resources Provisioning

### Advanceed

- Profiles
- Sources
- Enrichments
- Outreaches
- [Adaptative Sharding](../main/docs/305-adaptative-sharding.md)

