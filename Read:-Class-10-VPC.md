## What is VPC and how does it work?

A Virtual Private Cloud (VPC) is a virtual private network that enables the creation of an isolated cloud infrastructure within a public cloud environment. 

VPCs are composed of subnets, security groups, routes and gateways that work together to create a virtualized private network within the public cloud.
Subnets allow the VPC to be divided into smaller segments, each with its own range of IP addresses.
Security groups are virtual firewalls that control traffic entering and leaving the VPC, allowing organizations to define granular access rules.

## Why does VPC matter?

VPCs provide a layer of network isolation that separates applications and data from the public cloud environment, increasing the security of IT infrastructure. They can be configured with on-demand capabilities, enabling the scalability and flexibility needed to meet the changing needs of businesses. They can also be configured with connectivity options, such as VPNs and dedicated connections, allowing them to connect to local networks and other VPCs.

VPCs often offer security features, such as security groups and access control lists (ACLs), to control access to network resources and protect data.
Configuring a VPC often requires technical knowledge in networking and security, so businesses may choose to use managed cloud services such as Amazon VPC and Google Cloud VPC to simplify configuration and management.

## How can one host within a VPC any services that need to be public?

Normally, instances within a VPC are not directly accessible from the public internet as they are protected by default.
To make a service from an instance within the VPC publicly accessible, an "internet gateway" option must be configured for the VPC. The internet gateway is a service that allows instances within the VPC to communicate with the public internet, allowing services to be accessed from outside the VPC.
Once the internet gateway is configured, you can associate a public IP address with an instance within the VPC to make it publicly accessible.

## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?

**Services that could be in the publicly accessible part of the VPC:**

Internet accessible websites and web applications, such as an e-commerce website or a social media application.
Online game servers that need to be accessible over the internet to external players.
Public APIs that allow other services and applications to communicate with your system.

**Services that could be in the internally accessible part of the VPC only:**

Databases and application servers that do not need to be publicly accessible, such as a MySQL database server.
Shared file storage servers and other internal services that need to be accessed only by company employees.
Batch-processing servers that run large-scale processing jobs without the need for user interaction.

## What are the trade-offs of using a VPC vs traditional infrastructure?

Advantages of VPC:

![https://s7280.pcdn.co/wp-content/uploads/2020/08/cloud-comparison.jpg.optimal.jpg](https://s7280.pcdn.co/wp-content/uploads/2020/08/cloud-comparison.jpg.optimal.jpg)

## Things I want to know more about