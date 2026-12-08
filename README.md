
# AWS Cloud Computing Notes

## 1. EBS (Elastic Block Store)

EBS is block-level storage attached to an EC2 instance. It works like a hard disk for a virtual server.

### Features
- Data persists after stopping an EC2 instance.
- Each EBS volume belongs to one Availability Zone.
- EC2 and EBS must be in the same AZ.
- EBS snapshots are used for backups.
- Volume size can be increased.
- You pay for provisioned storage.

### EBS Volume Types

| Type | Use Case |
|---|---|
| gp3 / gp2 | General-purpose storage |
| io1 / io2 | High-performance databases |
| st1 | Throughput-intensive workloads |
| sc1 | Infrequently accessed data |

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
- **Key Pair:** Used to securely connect to Linux instances through SSH.
- **Security Group:** Virtual firewall controlling inbound and outbound traffic.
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
3. **Savings Plans:** Commit to a consistent usage amount for lower prices.
4. **Spot Instances:** Use spare AWS capacity at discounted prices; instances can be interrupted.

### Stop vs Terminate

| Stop | Terminate |
|---|---|
| Instance is shut down | Instance is deleted |
| EBS data remains | Root EBS volume is deleted by default |
| Can start again | Cannot restart the same instance |
| No instance compute charge while stopped | No instance compute charge after termination |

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
