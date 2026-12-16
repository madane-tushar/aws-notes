# AWS Cloud Computing Notes

## 1. EBS (Elastic Block Store)

EBS is block-level storage attached to an EC2 instance. It works like a hard disk for a virtual server.

### Features
- Data persists after stopping an EC2 instance.
- Each EBS volume belongs to one Availability Zone.
- EC2 and EBS must be in the same AZ.
- A volume attaches to one instance at a time (only io1/io2 support Multi-Attach).
- EBS snapshots are used for backups. They are stored in S3 (managed by AWS) and can be used to move a volume to another AZ or Region.
- Volume size can be increased without downtime (it cannot be decreased).
- You pay for provisioned storage, whether or not you use all of it.

### EBS Volume Types

| Type | Category | Use Case |
|---|---|---|
| gp3 / gp2 | SSD | General-purpose storage (gp3 is newer and cheaper) |
| io1 / io2 | SSD | High-performance databases |
| st1 | HDD | Throughput-intensive workloads (big data, logs) |
| sc1 | HDD | Infrequently accessed data (lowest cost) |

### EBS vs S3 vs EFS

| Feature | EBS | S3 | EFS |
|---|---|---|---|
| Storage | Block | Object | File |
| Usage | EC2 disk | Files and backups | Shared files |
| Access | Attached to EC2 (same AZ) | API / Internet | Multiple EC2 instances (across AZs) |
| Example | OS, Database | Images, PDFs | Shared application files |

---

## 2. EC2 (Elastic Compute Cloud)

EC2 provides virtual servers in AWS Cloud. You can select the operating system, CPU, RAM and storage.

### Important EC2 Components

- **AMI:** Template used to launch an EC2 instance.
- **Instance Type:** Defines CPU and memory capacity.
- **Key Pair:** Used to securely connect to instances (SSH for Linux, password decryption for Windows).
- **Security Group:** Virtual firewall at the instance level controlling inbound and outbound traffic. It is stateful and allow-only.
- **EBS Volume:** Storage attached to an EC2 instance.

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
3. **Savings Plans:** Commit to a consistent usage amount (per hour) for 1 or 3 years for lower prices.
4. **Spot Instances:** Use spare AWS capacity at big discounts; instances can be interrupted by AWS with a 2-minute warning.

### Stop vs Terminate

| Stop | Terminate |
|---|---|
| Instance is shut down | Instance is deleted |
| EBS data remains | Root EBS volume is deleted by default |
| Can start again | Cannot restart the same instance |
| No compute charge while stopped, but EBS storage is still billed | No further charges once terminated (after attached volumes are deleted) |
| Public IP changes on restart (unless Elastic IP is used) | Not applicable |

### Important Points
- EC2 is used to host applications and websites.
- Security Groups control network traffic.
- EBS provides persistent block storage.
- AMI helps create new EC2 instances.

---

## AWS Learning Progress

- [x] EBS
- [x] EC2
- [ ] S3
- [ ] IAM
- [ ] VPC
- [ ] Load Balancer
- [ ] Auto Scaling
- [ ] RDS
- [ ] Route 53
