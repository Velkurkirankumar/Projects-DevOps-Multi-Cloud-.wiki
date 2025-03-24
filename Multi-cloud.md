## march 18

### Aws and Azure cloud


**Backup and Archival**

- Backup is taken for recovering from failures quickly whereas archiving is done to recover from disasters & it will take more time.
- Cloud is all about using some one else’s hardware
- AWS and Azure offer Backup and Archival solutions

**What are different storage needs for organization**

- Disk Storage: A disk typically is attached to a server
- Network Storage: A disk that is typically mounted on multiple systems with in a network
- Blob Storage: This storage refers to accessing the data over internet with urls

**Disks**
- A disk typically needs a filesystem to be identified by OS. Windows supports NTFS and linux has many filesystems (ext4, xfs,..)
- In window a disk can be partitioned and drives (C, D..) can be created
- In linux, a disk can be partitioned and mounted

![image](https://github.com/user-attachments/assets/4bfb306f-b9d4-430c-ae82-eb6239fd4f18)


## March 19

### Disk Performance
- **Hardware Types**: Disks have the following hardware types
     - Magnetic Disks
     - HDD (Hard disk Drive)
     - SSD (Solid State Drives)
- To measure the harddisk performance we have two units
     - IOPS (I/O per second):
     - Throughput

![image](https://github.com/user-attachments/assets/7d7b49d0-056f-4fa9-a3e8-52f407b11d01)

#### Units of measurement:
- 1 kibi (kib) = 1024 bytes
- 1 kb = 1000 bytes
- When you create storage in cloud we get (GiB, MiB, KiB, TiB) options
**Storage Migration is of two Types**

**Online:**
- Agent Based
- Dedicated Hardware (Regular Data Transfers)

**Offline: (One-time)**

### AWS Snowball
- [ Azure](https://directdevops.blog/2025/03/19/multicloud-classroom-notes-19-mar-2025/#) Data Box

#### **Virtualization**
**Explore Virtualization and findout what vmware, kvm and Hyper-V are ?**

- Virtualization is a technology that allows multiple virtual machines (VMs) to run on a single physical hardware system by creating an abstraction layer over the hardware. This enables more efficient use of resources and is foundational for cloud computing. Three prominent virtualization technologies are VMware, KVM (Kernel-based Virtual Machine), and Hyper-V.

**VMware**

- **Overview:** VMware is a leading provider of virtualization and cloud computing software, founded in 1998 and now a subsidiary of Dell Technologies. Its primary product is the VMware hypervisor, which allows multiple VMs to operate on a single physical server, each capable of running its own operating system.

**Key Features:**

- **Type 1 Hypervisor:** VMware's hypervisor runs directly on the hardware, providing high performance and resource management.

- **Product Suite:** Includes VMware vSphere for server virtualization, VMware NSX for network virtualization, and VMware Cloud on AWS for cloud services.

- **Use Cases:** Widely used in enterprise environments for server consolidation, disaster recovery, and cloud infrastructure.

**KVM (Kernel-based Virtual Machine)**

- **Overview:** KVM is an open-source virtualization technology integrated into the Linux kernel. It transforms Linux into a Type 1 hypervisor, allowing it to host multiple isolated VMs.

**Key Features:**

- **Performance:** Offers near-native performance due to its integration with the Linux kernel and support for hardware-assisted virtualization (Intel VT or AMD-V).

- **Scalability:** Capable of running thousands of VMs on a single host, making it suitable for both small businesses and large data centers.

- **Cost-Effectiveness:** Being open-source, KVM has no licensing costs and benefits from community support and continuous development.

**Hyper-V**

- **Overview:** Hyper-V is Microsoft’s hardware virtualization product that allows users to create and manage VMs. It is included in Windows Server and some client versions of Windows.

**Key Features:**

- **Type 1 Hypervisor:** Runs directly on the host hardware, providing efficient resource utilization.

- **Integration with Windows:** Seamlessly integrates with Windows environments, making it ideal for organizations using Microsoft products.

- **Use Cases:** Commonly used for creating private clouds, virtual desktop infrastructure (VDI), and development/testing environments.


## March 20

## AWS Storage Services
- **Storage Services offered by AWS**

![image](https://github.com/user-attachments/assets/6e8c1674-29c6-4c39-b198-a387bad2198f)

- In addition to the above services we also have EBS (Elastic Block Storage) which is used by virtual machines (EC2 instances)



## Azure Storage Services

- Storage Services offered by [ Azure](https://directdevops.blog/2025/03/20/multicloud-classroom-notes-20-mar-2025/#)

![image](https://github.com/user-attachments/assets/718980e9-e14f-4930-93f2-b64df3590a36)

### Categories

- Disk Storage (Block Storage)
- File Shares (Network Storage)
- Blob Storage
- Hybrid Storage Solutions
- CDN

### Activities

- Managing Storage
- Managing Backups & Archivals
     - Full Backups
     - Incremental Backups

### SnapShot

- This is copy of a disk at a particular time
- Snapshots can be implemented using
    - Terms
    - Latency

![image](https://github.com/user-attachments/assets/358d425d-7f0a-4ac8-abf0-c5ecda4afbc4)


### Global Infra

- [Azure Global infra](https://datacenters.microsoft.com/globe/explore/)
- [AWS Global Infra](https://aws.amazon.com/about-aws/global-infrastructure/)


### Cloud Infra categories

- Region
- Availability Zone
- Edge Locations
- PoP locations
- 5G Zone
- Local Zones (AWS)


## March 22

### Blob Storage

- This is a file [ storage](https://directdevops.blog/2025/03/22/multicloud-classroom-notes-22-mar-2025/#) where
    - you need not deal with filesystems
    - you can access the files over http(s)
    - you can use this for any file types
    - you can treat it is as unlimited storage.
    - individual file size restrictions are applicable (5TB)

**Why do we need this?**

- Google Drive, One Drive, iCloud all of them are internally blob storages.
- All streaming/ott platforms uses blob storages
- Data lakes on Blob storage

**How cloud’s charge for Blob [ Storage](https://directdevops.blog/2025/03/22/multicloud-classroom-notes-22-mar-2025/#) ? Google Cloud Platform training**

- Size
- Data transfer costs

**To fine tune costs we have pricing models**

- Frequently accessed data:
     - Storage cost will be high
     - Data transfer cost will be least

- In-Frequently accessed data:
     - Storage cost will be less
     - Data transfer cost will be high

- Archival Storage:
     - Storage cost will be least
     - Data transfer (accessing) might not be allowed

- Blob Storages have options to enable them as Data Lakes.
- Blob Storages will have integration with Content Delivery Networks (CDN)
- Blob Storages can serve web applications (Static Webpages – HTML CSS, JavaScript)

### AWS

#### Infrastructure

- **Region:** This is geographical area which has Availability Zones (AZ)
- **AZ:** This a location/site with in region where AWS hosts datacenters

#### S3

- Simple Storage Service (S3) is a service offered by AWS for Blob Storages.
- To use S3 we need to create a bucket (S3 Bucket)
- A Bucket will have a unique name across AWS.
- We can consider Bucket as unlimited storage with a restriction of individual file size cannot be greater than 5 TB
- Bucket will have permissions of who can access the data
- Buckets support versioning.

#### Terms

- **Bucket:** Bucket can have objects or folders or both
- **Object:** This represents file
- **Permission**

#### Creating first s3 bucket

- I will be creating s3 bucket in Hyderabad region with public read access enabled

![image](https://github.com/user-attachments/assets/72e26ceb-21fe-4a1a-828a-f42cdb3637a4)

![image](https://github.com/user-attachments/assets/548b6678-113c-47b1-8419-b9c9cecd95c6)

- While creating bucket ensure ACL’s are enabled, and unselect disable public access

![image](https://github.com/user-attachments/assets/f55932f9-7055-4300-8632-b2e63912d88f)


#### **Uploading content to buckets**
- Navigate into s3 bucket

![image](https://github.com/user-attachments/assets/23b7bd3c-5982-4b53-9b13-0b1d026d5e29)

Upload any file (png or mp3 or mp4 or pdf)

![image](https://github.com/user-attachments/assets/24eed6f2-1742-458a-a7ba-d716934dc5ea)
![image](https://github.com/user-attachments/assets/63b6d39e-3f8d-4be0-b185-57e03b78edfb)

#### **Delete the buckets**
- S3 buckets have to be empty before delete
- **Note:** Watch classroom video for steps

#### **Exercise**
- Create an s3 bucket in any region
- upload 3 files
- Ensure you can access over http(s)
- Delete the buckets

## March 23

### S3 Contd

#### Storage Classes

- [S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- When we upload data into s3 bucket, it creates multiple copies and stores it in multiple locations
- This is done to address two major factors
    - Durability: Chance of data getting lost or corrupted.
    - Availability: How much data is available for access.

- Frequently accessed Data
- **Standard:**
      - This is default [ storage](https://directdevops.blog/2025/03/23/multicloud-classroom-notes-23-mar-2025/#) class. As part of free tier accounts we 
        can use 5GB of Standard Storage for free.
      - Availability: 99.99%
      - Durability: 99.99999999999 (eleven 9s)
      - High storage cost and less access cost
- S3 Express One Zone
- Reduced Redundancy Storage

- Infrequently accessed Data
    - S3 Standard-IA
    - S3 One Zone-IA

- Rarely accessed Data
    - S3 Glacier Instant Retrieval (GLACIER_IR)
    - S3 Glacier Flexible Retrieval (GLACIER)
    - S3 Glacier Deep Archive (DEEP_ARCHIVE)


# AWS S3 Storage Classes Comparison

| Storage Class                    | Use Cases                                                  | Durability            | Availability | Latency        | Minimum Storage Duration | Retrieval Charges     |
|-----------------------------------|-----------------------------------------------------------|-----------------------|--------------|---------------|-------------------------|----------------------|
| S3 Standard                      | Frequently accessed data (e.g., websites, big data)      | 99.999999999% (11 nines) | 99.99%       | Milliseconds   | None                    | None                 |
| S3 Intelligent-Tiering           | Data with unknown or changing access patterns            | 99.999999999% (11 nines) | 99.9%        | Milliseconds   | None                    | None                 |
| S3 Standard-IA                   | Infrequently accessed data needing rapid access         | 99.999999999% (11 nines) | 99.9%        | Milliseconds   | 30 days                 | Per GB retrieved     |
| S3 One Zone-IA                   | Re-creatable infrequently accessed data stored in a single zone | 99.999999999% (11 nines) | 99.5%        | Milliseconds   | 30 days                 | Per GB retrieved     |
| S3 Glacier Instant Retrieval     | Archive data that needs immediate access                | 99.999999999% (11 nines) | 99.9%        | Milliseconds   | 90 days                 | Per GB retrieved     |
| S3 Glacier Flexible Retrieval    | Rarely accessed long-term archive data                  | 99.999999999% (11 nines) | 99.9%        | Minutes to hours | 90 days                 | Per GB retrieved     |
| S3 Glacier Deep Archive          | Long-term archive data accessed once or twice per year  | 99.999999999% (11 nines) | 99.9%        | Hours          | 180 days                | Per GB retrieved     |



- Intelligent Tiering: In this case depending on your access patterns, storage class is automatically chosen.


#### Choosing storage classes

- Create an s3 bucket with acls enabled is Block public access is unchecked
- Upload any file and add public-read access
- Navigate to the properties section

![image](https://github.com/user-attachments/assets/07ba0513-42ea-42c9-aa5e-8a0391d3c901)

- Once the file is uploaded

![image](https://github.com/user-attachments/assets/b3a893c4-7b5d-40f1-9c01-cde1e03c265a)

![image](https://github.com/user-attachments/assets/ff0682bd-cb46-43e7-a2bc-1684776a1660)

- AWS Offers lifecycle tranistion rules

![image](https://github.com/user-attachments/assets/926e4984-2238-44bb-ac91-9c12815e9186)

![image](https://github.com/user-attachments/assets/ffdc0c23-5920-4e54-b582-c188826db39b)

- If the access patterns are not predictable then use intelligent tiering.
