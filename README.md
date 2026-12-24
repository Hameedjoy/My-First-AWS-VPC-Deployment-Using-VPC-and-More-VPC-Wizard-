This project documents my first practical experience creating and deploying a Virtual Private Cloud (VPC) on Amazon Web Services (AWS) using the VPC and more.
The purpose of this project was to understand how AWS networking infrastructure is provisioned and how different networking components work together to provide connectivity, isolation, and communication within a cloud environment.


                  My Objectives

To Understand how to create an AWS VPC, configure IPv4 CIDR blocks, create public and private subnets, understand the purpose of an Internet Gateway, configure a NAT Gateway for private subnet internet access, understand the use of an S3 Gateway Endpoint, enable DNS resolution and DNS hostnames and I understand AWS Availability Zones and network infrastructure.

VPC Configuration
```
Configuration   |       Details
VPC Name        |    My First VPC
Creation Method |    VPC and more
IPv4 CIDR Block |    10.0.0.0/16
IPv6 CIDR       |    No IPv6 CIDR because I didn't use IPv6 
Tenancy         |    Default
Public Subnets  |    1
Private Subnets |    1
DNS Resolution  |    Enabled
DNS Hostnames   |    Enabled
VPC Encryption Control | None
Availability Zones | 1
```
![My VPC Details](./project%20Images/My%20VPC%20Details.jpg)


## Subnet Configuration

### Public Subnet

Availability Zone: eu-north-1c
IPv4 CIDR: 10.0.4.0/24

![My VPC Public Subnet](./project%20Images/My%20VPC%20Public%20Subnet.jpg)

### Private Subnet

IPv4 CIDR: 10.0.128.0/22

![My VPC Private Subnet](./project%20Images/My%20VPC%20Private%20Subnet.jpg)


## Route Table Configuration

### Public Route Table

The public route table controls the traffic leaving the public subnet. It contains a route that directs internet-bound traffic to the Internet Gateway, allowing resources in the public subnet to communicate with the internet.

![My VPC Public Routing Table](./project%20Images/My%20VPC%20Public%20Routing%20Table.jpg)

### Private Route Table

The private route table controls traffic from the private subnet. It uses a NAT Gateway as the route target for outbound internet connectivity, allowing private resources to access the internet without being directly exposed to incoming internet connect
ions.

![My VPC Private Routing](./project%20Images/My%20VPC%20Private%20Routing.jpg)

## Elastic IP Address

Allocated an Elastic IP address from Amazon's pool of IPv4 addresses before creating the VPC.

![My VPC Elastic IP](./project%20Images/My%20VPC%20Elastic%20IP.jpg)


## NAT Gateway

Selected the Regional Zone NAT Gateway option to provide outbound internet connectivity for resources in the private subnet.

![My VPC NAT Gateway](./project%20Images/My%20VPC%20NAT%20Gateway.jpg)


## S3 Gateway Endpoint

Selected an S3 Gateway Endpoint to enable private connectivity between resources in the VPC and Amazon S3.


## Internet Gateway

Provisioned as part of the VPC and more configuration to support internet connectivity for the public subnet.

![My VPC Internet Gateway](./project%20Images/My%20VPC%20Internet%20gateway.jpg)


## I have practical exposure to

1. AWS VPC creation and configuration.
2. Public and private subnet architecture.
3. IPv4 addressing and CIDR notation.
4. NAT Gateway and Internet Gateway functionality.
5. VPC endpoints and private connectivity to AWS services.
6. DNS configuration in AWS networking
