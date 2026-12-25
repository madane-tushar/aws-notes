# AWS Cloud Computing Notes ☁️

A collection of AWS Cloud Computing study notes, hands-on practicals, Linux commands, AWS configurations, and interview preparation topics.

---

## 📚 AWS Topics Covered

## 1. EBS (Elastic Block Store)

EBS is block-level storage attached to an EC2 instance. It works like a hard disk for a virtual server.

### Features

- Data persists after stopping an EC2 instance.
- Each EBS volume belongs to one Availability Zone (AZ).
- EC2 and EBS must be in the same AZ for normal attachment.
- Normally, one EBS volume attaches to one instance at a time.
- io1 and io2 support Multi-Attach under specific configurations.
- EBS snapshots are incremental backups managed by AWS and stored in S3 behind the scenes.
- Snapshots can be used to create volumes in another AZ or Region.
- Volume size can be increased without downtime, but cannot be decreased in place.
- You pay for provisioned storage, even if you don't use all of it.

### EBS Volume Types

| Type | Category | Use Case |
|---|---|---|
| gp3 / gp2 | SSD | General-purpose storage |
| io1 / io2 | SSD | High-performance databases |
| st1 | HDD | Big data and log processing |
| sc1 | HDD | Infrequently accessed data |

### EBS vs S3 vs EFS

| Feature | EBS | S3 | EFS |
|---|---|---|---|
| Storage | Block | Object | File |
| Usage | EC2 disk | Files and backups | Shared files |
| Access | Attached to EC2 | API / Internet | Multiple EC2 instances |
| Example | OS, Database | Images, PDFs | Shared application files |

---

## 2. EC2 (Elastic Compute Cloud)

EC2 provides virtual servers in AWS Cloud. You can select the operating system, CPU, RAM and storage.

### Important EC2 Components

- **AMI:** Template used to launch an EC2 instance.
- **Instance Type:** Defines CPU and memory capacity.
- **Key Pair:** Used to securely connect to instances (SSH for Linux, password decryption for Windows).
- **Security Group:** Virtual firewall controlling inbound and outbound traffic. It is stateful and allow-only.
- **EBS Volume:** Persistent block storage attached to an EC2 instance.
- **Elastic IP:** Static public IPv4 address.
- **User Data:** Startup scripts used to configure an EC2 instance.

### EC2 Instance Families

| Family | Purpose |
|---|---|
| T3 | General purpose / Burstable |
| M5 | General purpose |
| C5 | Compute optimized |
| R5 | Memory optimized |

### EC2 Pricing Models

1. **On-Demand:** Pay for the compute capacity you use without long-term commitment.
2. **Reserved Instances:** Commit for 1 or 3 years for discounted pricing.
3. **Savings Plans:** Commit to a consistent usage amount per hour for 1 or 3 years.
4. **Spot Instances:** Use spare AWS capacity at discounted prices. Instances can be interrupted by AWS, generally with a 2-minute warning.

### Stop vs Terminate

| Stop | Terminate |
|---|---|
| Instance is shut down | Instance is deleted |
| EBS data normally remains | Root EBS volume is deleted by default |
| Can start again | Cannot restart the same instance |
| No compute charge while stopped, but EBS storage is billed | Retained EBS volumes may still incur charges |
| Auto-assigned public IP may change on restart | Instance public IP is released |

### Important Points

- EC2 is used to host applications and websites.
- Security Groups control network traffic.
- EBS provides persistent block storage.
- AMI helps create new EC2 instances.
- Elastic IP provides a static public IPv4 address.

---

## 3. S3 (Simple Storage Service)

S3 is an object storage service used to store and retrieve files such as images, videos, PDFs, backups and static website files.

### Features

- Stores data in buckets as objects.
- Highly durable storage.
- Supports versioning.
- Supports lifecycle policies.
- Provides storage classes.
- Supports bucket policies and access management.
- Can host static websites.

### S3 Storage Classes

| Storage Class | Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Changing access patterns |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequent access in one AZ |
| S3 Glacier Instant Retrieval | Archive with instant access |
| S3 Glacier Flexible Retrieval | Archive storage |
| S3 Glacier Deep Archive | Long-term archival |

### S3 Important Concepts

- Bucket
- Object
- Bucket Policy
- Versioning
- Lifecycle Rules
- Static Website Hosting
- Block Public Access

---

## 4. IAM (Identity and Access Management)

IAM is an AWS service used to manage users, groups, roles and permissions securely.

### IAM Components

| Component | Purpose |
|---|---|
| IAM User | Individual AWS identity |
| IAM Group | Collection of IAM users |
| IAM Role | Temporary permissions for trusted entities |
| IAM Policy | Defines permissions |
| MFA | Adds an extra layer of authentication |

### Important Points

- Follow the principle of least privilege.
- Avoid using the root account for daily activities.
- Enable MFA.
- Use IAM roles for EC2 applications.
- Assign only required permissions.

---

## 5. VPC (Virtual Private Cloud)

VPC is a logically isolated virtual network in AWS where you launch and manage cloud resources.

### Important Components

- VPC
- Subnet
- Route Table
- Internet Gateway
- NAT Gateway
- Security Group
- Network ACL
- Elastic IP

### Subnet Types

| Type | Purpose |
|---|---|
| Public Subnet | Resources with a route to an Internet Gateway |
| Private Subnet | Resources without a direct route to an Internet Gateway |

### Important Points

- A VPC is created inside an AWS Region.
- Subnets belong to one Availability Zone.
- Internet Gateway provides internet connectivity for public subnet routing.
- NAT Gateway allows private subnet resources to initiate outbound internet connections.
- Security Groups are stateful.
- Network ACLs are stateless.

---

## 6. Load Balancer

Elastic Load Balancing distributes incoming traffic across multiple targets such as EC2 instances.

### Types of Load Balancers

| Type | Purpose |
|---|---|
| Application Load Balancer (ALB) | HTTP and HTTPS traffic |
| Network Load Balancer (NLB) | High-performance TCP, UDP and TLS traffic |
| Gateway Load Balancer (GWLB) | Deploy and scale virtual network appliances |
| Classic Load Balancer (CLB) | Previous-generation load balancing |

### ALB Important Concepts

- Listener
- Target Group
- Health Check
- Load Balancer DNS
- Routing Rules
- Availability Zones

---

## 7. Auto Scaling

Auto Scaling automatically increases or decreases the number of EC2 instances based on demand and configured scaling policies.

### Features

- Automatically launches EC2 instances.
- Terminates instances when demand decreases.
- Maintains desired capacity.
- Improves application availability.
- Works with Elastic Load Balancing.

### Important Concepts

- Launch Template
- Auto Scaling Group
- Minimum Capacity
- Maximum Capacity
- Desired Capacity
- Scaling Policies

---

## 8. RDS (Relational Database Service)

RDS is a managed relational database service provided by AWS.

### Supported Database Engines

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- Amazon Aurora

### Features

- Automated backups.
- Database snapshots.
- Multi-AZ deployment.
- Read Replicas.
- Automatic software maintenance options.
- Monitoring through CloudWatch.

---

## 9. Route 53

Route 53 is an AWS DNS service used to route domain names to internet applications and services.

### Features

- Domain registration.
- DNS management.
- Health checks.
- Routing policies.
- Domain-to-application mapping.

### Routing Policies

- Simple Routing
- Weighted Routing
- Latency-Based Routing
- Failover Routing
- Geolocation Routing
- Geoproximity Routing
- Multivalue Answer Routing

---

## 🛠️ AWS Practical Learning

Hands-on practicals covered and planned:

- [x] EBS – Elastic Block Store
- [x] EC2 – Instance Creation and SSH Connection
- [x] Linux Commands and Server Management
- [x] Elastic IP
- [x] VPC – Default VPC Practical
- [x] Application Load Balancer – Two EC2 Instances
- [x] EFS – Shared Storage Practical
- [ ] S3 – Bucket Creation and Static Website Hosting
- [ ] IAM – Users, Groups and Roles
- [ ] NAT Gateway
- [ ] Auto Scaling Group
- [ ] RDS – Database Connection
- [ ] Route 53 – Domain Configuration
- [ ] CloudWatch – Monitoring and Alarms
- [ ] SNS and Lambda Integration
- [ ] Docker and AWS Deployment

---

## 📖 AWS Learning Progress

| No. | Topic | Status |
|---|---|---|
| 1 | EBS | Completed |
| 2 | EC2 | Completed |
| 3 | S3 | Pending |
| 4 | IAM | Pending |
| 5 | VPC | Completed |
| 6 | Load Balancer | Completed |
| 7 | Auto Scaling | Pending |
| 8 | RDS | In Progress |
| 9 | EFS | Completed |
| 10 | Route 53 | Pending |
| 11 | Elastic IP | Completed |
| 12 | CloudWatch | Pending |
| 13 | Lambda | Pending |
| 14 | SNS | Pending |

---

## 🎯 Learning Goals

- Understand AWS Cloud Computing fundamentals.
- Perform real-time AWS console practicals.
- Learn Linux commands and SSH connections.
- Deploy full-stack applications on EC2.
- Connect AWS RDS with web applications.
- Configure Load Balancer and Auto Scaling.
- Understand cloud networking and security.
- Prepare for AWS Cloud and DevOps interviews.

---

## 👨‍💻 Author

**AWS Cloud Computing Learning Journey**

Currently learning AWS Cloud Computing through theoretical concepts, hands-on practicals, and real-world deployment scenarios.

**Status:** Currently Learning AWS Cloud Computing ☁️

---
