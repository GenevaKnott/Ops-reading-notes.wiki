### Imaging, Backup, and Recovery
[How to: Get started with Veeam Backup Free Edition](https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html)

[User Guide](https://www.veeam.com/documentation-guides-datasheets.html?productId=42&version=product%3A42%2F162)

+   veeam is a free tool for backing up virtual machines (VMs) in VMware and Hyper-V environments

+ Some powerful features included in the Backup Free Edition include: 

+ VeeamZIP Backup
+ Veeam Explorer for Exchange
+ Veeam Explorer for Storage 
+ Snapshots 
+ Veeam Explorer for SharePoint
+ Quick Migration for VMware
+ File Copy Job
+ VM Copy Job
+ FastSCP Editor
+ Native tape support
+ File level recovery from backup
+ Whole VM recovery from backup
+ VM file recovery from backup (VMX, + VHD, VMDK, etc.)

Three powerful categories include: 

 **VeeamZIP** – Creates an ad-hoc backup of a running VM, being able to easily copy a backup to another host without having to power off the original VM

+ You have to specify only two things – the VM you want to backup and where your resulting backup file will go

+ You need to update a VM. 

+ You need to archive a VM. Create a deduplicated and compressed copy of a VM before removing it from your virtual infrastructure.

+ You need to copy a VM to a remote host or test lab. VeeamZIP encapsulates VM configuration. 

**Powerful and flexible restores** – Supports recovery scenarios, recovery of an entire VM, guest OS files and individual application items

+ Restoring VM files (.vmdk, .vmx and others for VMware; .vhd, .vhdx, .xml and others for Hyper-V).  Restores VM files directly from deduplicated, compressed backups.

+ You can restore an entire VM to the same location or to a new location.

+ Restoring VM disks (VMware). Restore the affected VM disk and connect it to the original or recovered VM.

+ Restoring guest OS files. Restore guest OS files for Windows FAT and NTFS file systems, and also ReFS with OS-level deduplication when running Windows Server 2012.  Restore guest files without having to extract the entire virtual disk image from the backup.

**Quick Migration (VMware** – Migrates a live VM between hosts or datastores with minimal downtime and without requiring clusters, shared storage, or even VMware vMotion or Storage vMotion

+ lets you migrate live VMs between hosts or datastores without requiring clusters, shared storage or advanced functionality that is not available in lower-level hypervisor editions

Additional in V7:

+ Native tape support: you can store individual files and VM backups on standalone tape drives and tape libraries (physical or virtual).

+ Advanced support for VMware vCloud Director. v7 implements enhanced backup and recovery support for VMware vCloud Director (vCD).

+ Veeam Explorer for Microsoft SharePoint

    + Search for individual items inside backups of SharePoint VMs
    + Recover items quickly and without agents
    + Send restored items as email attachments to specific users

### Things I want to no more about
