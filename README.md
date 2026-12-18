
# AWS Cloud Computing Notes

A collection of AWS Cloud Computing study notes, practical commands, and interview preparation topics.

---

## 1. EBS (Elastic Block Store)

EBS is block-level storage attached to an EC2 instance. It works like a hard disk for a virtual server.

### Features

- Data persists after stopping an EC2 instance.
- Each EBS volume belongs to one Availability Zone (AZ).
- EC2 and EBS must be in the same AZ.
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

## AWS Learning Progress

- [x] EBS (Elastic Block Store)
- [x] EC2 (Elastic Compute Cloud)
- [ ] S3 (Simple Storage Service)
- [ ] IAM (Identity and Access Management)
- [ ] VPC (Virtual Private Cloud)
- [ ] Load Balancer
- [ ] Auto Scaling
- [ ] RDS (Relational Database Service)
- [ ] Route 53

---

## Upcoming Topics

- S3 Bucket Creation and Configuration
- S3 Bucket Policy
- IAM Users, Groups and Roles
- VPC, Subnets and Route Tables
- Internet Gateway and NAT Gateway
- Application Load Balancer
- Auto Scaling Groups
- RDS Database Configuration
- Route 53 Domain Configuration

---

## Author

AWS Cloud Computing Learning Journey

**Status:** Currently Learning AWS Cloud Computing
