# AWS Notes

Short notes on AWS services, written while studying cloud computing.

## EBS (Elastic Block Store)
EBS is block-level storage that you attach to an EC2 instance, like a hard disk for a virtual computer.

- Data persists after the instance is stopped.
- A volume lives in a single Availability Zone, so the EC2 instance and the volume must be in the same AZ.
- You can take snapshots (backups), which are stored in S3.
- You can increase the volume size later, and you pay for the provisioned GB.

### Volume types
| Type | Use case |
|---|---|
| gp3 / gp2 | General purpose, most common |
| io1 / io2 | High-performance databases |
| st1 / sc1 | Large, low-cost HDD storage |

### EBS vs S3 vs EFS
- **EBS:** attached to one EC2 instance, used for the OS and databases.
- **S3:** object storage for files and backups, accessed over the internet.
- **EFS:** shared file system that many EC2 instances can use at the same time.

## EC2 (Elastic Compute Cloud)
EC2 gives you virtual servers (instances) in the cloud. You choose the operating system, CPU, memory, and storage, and pay for what you use.

- **AMI:** a template with the operating system and software used to launch an instance.
- **Instance type:** the hardware size, for example general purpose (t3, m5), compute optimized (c5), or memory optimized (r5).
- **Key pair:** used to connect to a Linux instance over SSH.
- **Security group:** a virtual firewall that controls inbound and outbound traffic for an instance.
- **EBS volume:** the disk attached to the instance (see the EBS section above).

### Pricing models
- **On-Demand:** pay per second or hour, no commitment.
- **Reserved Instances / Savings Plans:** commit for 1 or 3 years at a lower price.
- **Spot:** unused capacity at a big discount, but AWS can take it back.

### Stop vs terminate
- **Stop:** the instance shuts down, and the EBS volume and its data stay.
- **Terminate:** the instance is deleted, and the root EBS volume is deleted by default.
