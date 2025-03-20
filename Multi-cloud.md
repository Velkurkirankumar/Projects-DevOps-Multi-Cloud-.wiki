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

