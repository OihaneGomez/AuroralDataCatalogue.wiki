# AURORAL Data Catalogue 

---

## Table of Contents

1. [What is the AURORAL Data Catalogue?](#what-is-the-auroral-data-catalogue)
2. [Prerequisites](#prerequisites)
3. [Getting Started](#getting-started)
4. [Configuring the Service](#configuring-the-service)
5. [Running the Service](#running-the-service)
6. [Monitoring and Logging](#monitoring-and-logging)
7. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
8. [FAQ](#faq)
9. [References](#references)

---

## 1. What is the AURORAL Data Catalogue? #what-is-the-auroral-data-catalogue

The AURORAL Data Catalogue is an open data portal that provides a catalog of data resources from the entities participating in the AURORAL project. It serves as a key tool for showcasing and making accessible the datasets created within the project.

Unlike traditional data storage systems, the AURORAL Data Catalogue does not store data directly. Instead, it offers a centralized directory where resources are listed and linked to the locations (URIs) where the actual datasets are hosted. This approach ensures that data remains decentralized and under the control of the entities that produce it, promoting privacy and security.

The service is fully automated and works through the AURORAL middleware, which discovers and registers datasets from the AURORAL nodes in real time. By leveraging this middleware, the Data Catalogue provides an up-to-date view of available datasets, automatically reflecting any changes in the underlying data nodes, such as when a dataset is added or removed.

This cataloging service supports a wide range of domains, including mobility, energy, health, and tourism, among others, allowing organizations to share and discover data resources easily. Through this platform, users can search for and filter datasets based on various criteria, making it a powerful tool for fostering collaboration and innovation across different sectors.

![enter image description here](https://i.postimg.cc/BZLQcc2w/landingpage.png)

---

## 2. Prerequisites

Before using the AURORAL Data Catalogue service, ensure you meet the following requirements:

- **AURORAL Platform Account**: You must have an account on the [AURORAL Platform](https://auroral.bavenir.eu/). This is necessary for accessing and managing the data catalog service.
  
- **AURORAL Node Deployment**: You need to have a deployed AURORAL Node in your infrastructure. The node will serve as the interface to register and expose your datasets through the AURORAL middleware.

- **Community Membership**: Your node must be part of the Data Catalogue community within the AURORAL Neighbourhood Manager. This membership is required to facilitate the exchange of metadata between the service and the participating nodes.

- **Web of Things (WoT) Description**: Datasets must be described using the Web of Things (WoT) format. This ensures that the metadata is standardized and compatible with the AURORAL ecosystem.
