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
