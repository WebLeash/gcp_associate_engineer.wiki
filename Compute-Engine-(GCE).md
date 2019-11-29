### Low cost, automatic discounts
Google bills in second-level increments, so you only pay for the compute time you use.

### Predefined machine types
Compute Engine offers predefined virtual machine configurations for every need from micro instances to instances with up to 160 vCPUs and 3.75 TB of memory.

### Persistent disks
Network storage, up to 64 TB in size, can be attached to VMs as persistent disks. You can create persistent disks in HDD or SSD formats. If a VM instance is terminated, its persistent disk retains data and can be attached to another instance. You can also take snapshots of your persistent disk and create new persistent disks from that snapshot.

### Local SSD
Compute Engine offers always-encrypted local solid-state drive (SSD) block storage. Unlike standard persistent disks, local SSDs are physically attached to the server hosting the virtual machine instance offering very high input/output operations per second (IOPS) and very low latency compared to persistent disks. Local SSD sizes up to **3 TB are available** for any VM with at least 1 vCPU.

### Global load balancing
Global load-balancing technology helps you distribute incoming requests across pools of instances across multiple regions, so you can achieve maximum performance, throughput, and availability at low cost.

### Batch processing
Cost-effectively run large compute and batch jobs using preemptible VMs. Fixed pricing and no contracts or reservations make it easy: simply check a box when you create the VM and turn them off when the work is done.

### Compliance and security
All data written to persistent disk in Compute Engine is encrypted on the fly and then transmitted and stored in encrypted form. Compute Engine has completed ISO 27001, SSAE-16, SOC 1, SOC 2, and SOC 3 certifications, demonstrating our 

###Per-second billing
Google bills in second-level increments. You pay only for the compute time that you use.

### Shielded VM images
 offer security features like UEFI-compliant firmware, Secure Boot, and vTPM-protected Measured Boot. Compute Engine automatically starts the VM instance after you create it.


### Turn on Secure Boot  
Secure boot helps protect your VM instances against boot-level and kernel-level malware and rootkits.

### Turn on vTPM  
Virtual Trusted Platform Module (vTPM) validates your guest VM pre-boot and boot integrity, and offers key generation and protection

### Turn on Integrity Monitoring 
Integrity monitoring lets you monitor and verify the runtime boot integrity of your shielded VM instances using Stackdriver reports. 
Note: requires vTPM to be enabled.

### Pricing
**On-demand price (USD)**  **Preemptible price 	**1 year commitment price** 3 year commitment price **



### Live Migration
Compute Engine offers live migration to keep your virtual machine instances running even when a host system event occurs, such as a software or hardware update. Compute Engine live migrates your running instances to another host in the same zone rather than requiring your VMs to be rebooted. This allows Google to perform maintenance that is integral to keeping infrastructure protected and reliable without interrupting any of your VMs.

### Live migration keeps your instances running during:

* Regular infrastructure maintenance and upgrades.
* Network and power grid maintenance in the data centers.
* Failed hardware such as memory, CPU, network interface cards, disks, power, and so on. This is done on a best-effort basis; if a hardware fails completely or otherwise prevents live migration, the VM crashes and restarts automatically and a hostError is logged.
* Host OS and BIOS upgrades.
* Security-related updates, with the need to respond quickly.
* System configuration changes, including changing the size of the host root partition, for storage of the host image and packages.
* Live migration does not change any attributes or properties of the VM itself. The live migration process just transfers a running VM from one host machine to another host machine within the same zone. All VM properties and attributes remain unchanged, including internal and external IP addresses, instance metadata, block storage data and volumes, OS and application state, network settings, network connections, and so on.

### **You can't configure a preemptible instances to live migrate**.

### Live migration and GPUs
Instances with GPUs attached cannot be live migrated. They must be set to terminate and optionally restart. Compute Engine offers a 60-minute notice before a VM instance with a GPU attached is terminated. To learn more about these maintenance event notices, read Getting live migration notices.

***
### Example Command line
**gcloud **beta **compute** --project=mynetworkcloudguru **instances create** instance-2 **--zone**=us-central1-a **--machine-type**=n1-standard-1 **--subnet**=default **--network**-**tier**=PREMIUM -**-maintenance-policy**=MIGRATE -**-service-account**=819380786883-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append **--image**=debian-9-stretch-v20191121 -**-image-project**=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=instance-2 --reservation-affinity=any_