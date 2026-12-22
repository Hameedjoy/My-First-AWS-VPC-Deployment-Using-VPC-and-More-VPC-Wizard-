Hands-on AWS VPC deployment using the VPC and more (VPC wizard), configure public and private subnets, NAT Gateway, Internet Gateway, and S3 Gateway Endpoint.

This project documents my first practical experience creating and deploying a Virtual Private Cloud (VPC) on Amazon Web Services (AWS) using the VPC and more.
The purpose of this project was to understand how AWS networking infrastructure is provisioned and how different networking components work together to provide connectivity, isolation, and communication within a cloud environment.

##Objectives
```
I Understand how to create an AWS VPC, configure IPv4 CIDR blocks, create public and private subnets, understand the purpose of an Internet Gateway, configure a NAT Gateway for private subnet internet access, understand the use of an S3 Gateway Endpoint, enable DNS resolution and DNS hostnames and I understand AWS Availability Zones and network infrastructure.
```
##VPC Configuration
```
###Configuration   |       ###Details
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

##Subnet Configuration
```
###Public Subnet

Availability Zone: eu-north-1c
IPv4 CIDR: 10.0.4.0/24

###Private Subnet

IPv4 CIDR: 10.0.128.0/22
```
##Additional Networking Components
```
###Elastic IP Address

Allocated an Elastic IP address from Amazon's pool of IPv4 addresses before creating the VPC.
```
###NAT Gateway
```
Selected the Regional Zone NAT Gateway option to provide outbound internet connectivity for resources in the private subnet.
```
###S3 Gateway Endpoint
```
Selected an S3 Gateway Endpoint to enable private connectivity between resources in the VPC and Amazon S3.
```
###Internet Gateway
```
Provisioned as part of the VPC and more configuration to support internet connectivity for the public subnet.
```

I have practical exposure to:

1. AWS VPC creation and configuration.
2. Public and private subnet architecture.
3. IPv4 addressing and CIDR notation.
4. NAT Gateway and Internet Gateway functionality.
5. VPC endpoints and private connectivity to AWS services.
6. DNS configuration in AWS networking.

Project Screenshots

Screenshots documenting the deployment process and AWS configurations will be added below.
