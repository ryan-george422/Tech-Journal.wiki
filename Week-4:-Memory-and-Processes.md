
# 

# Chapter 7

Monday, September 16, 2024

5:46 PM

## Storage Devices Overview

A storage device is any device or media that holds data such as photos, pdfs, movies, and other types of documents on optical, flash, and magnetic media (Previously there was paper).

Data can be stored in the cloud which means that the storage device is provided by a service provider such as Amazon, Microsoft, Google, SugarSync, Box, Dropbox, and many others and you pay for an amount of storage on their platform.

Some services that can be done include site backups, offsite storage, and data synchronization.

## Hard Drive Overview

One of the more prevalent types of media that can be mounted inside a computer case, or attached externally to a USB, eSATA, eSATAp port.

They can store just as much data as flash drives and are cheaper for now. They move faster than tape drives but not as fast as flash media and have a seek time.

Hard disks used to be huge as noted in the case of MicroNova or in the DEC Rainbow 100 (IBM PC Compatible).

These can now store up to 100 TB and come in various form factors such as 5.25 inch, 3.5 inch, 2.5 inch, 1.8 inch, and previously 1 inch Microdrives that would fit in PCMCIA slots over PATA.

**External Enclosure Drives:** These can be standard hard disks attached using USB, eSATA, eSATAp, or even FireWire and may include a cooling fan with a filter as a hard disk platter must remain clean to work.

Traditional hard drives or Winchesters have hard surfaces known as platters that now store data on both sides in a dense fashion.

Each platter has two read/write heads one for the top and one for the bottom floating on a cushion of air to prevent scratching the platter and destroying the data. This is connected to the actuator arm that moves the head.

Data is written by using electromagnetism.

There are two motors, the actuator head motor (previously a stepper motor), and the platter motor that spins at different speeds such as 5400, 7200, 10000, 15000 the faster the rotational speed the faster the data transfer rate, however this is more prone to head crashing and motor failure.

**Head Crash:** This is when the read/write head touches the platter and can be called a head-to-disk interference and these can destroy the platters and corrupt data by damaging the sectors.

**MTBF:** Mean Time Between Failures the average number of hours before a drive is likely to fail.

The magnetic hard drive has concentric circles each of which is a track and the tracks are numbered starting with the outer most  track (same applies to optical media) which is called track 0 and one corresponding track on all surface of a hard drive is a **cylinder.**

**Cylinders 0 consists of all track 0s and same for all other cylinders.**

Each track is split into densely configured sectors that contains 512 bytes.

## SSD Overview

These are storage that use DRAM or nonvolatile flash memory technologies instead of using moving parts found in hard disks. These don't produce as much heat, are quieter, secure, long-lasting, and fast. However, these have a limited number of read and write cycles.

SSDs are common in nearly all types of devices and can withstand motion

Writing data on an SSD mmeans one may have to do an erase operation in which data is moved from one place to another.

**Write Amplification:**  this is the minimum amount of memory storage space affected by a write request. If 4KB of information is written it has to erase a whole 128KB block writing takes longer than reading on SSDs

**Wear Leveling:** This is a technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly.

To track wear there are reserved blocks, software, or a combination.

Today SSDs use NAND structures where a 1 bit indicates that no data is stored in a particular location and a 0 bit indicates the presence of data.

**NAND flash memory:** Retains data even when the device is powered off and uses types of technologies SLCs and MLCs.

**SLCs**: These store 1 bit in each memory cell and last longer but are more expensive.

**MLCs**: store more than 1 bit in each memory cell but have slower transfer speeds.

SSDs still cost a bit more than hard drives but that is changing a bit.

There are hybrid SSDs called SSHDs as well which use both mechanical and flash technologies.

## Hard Drive Interfaces Overview

There are two major hard drive interfaces the Integrated Drive Electronics (IDE)  also known as the AT attachment (ATA) or Enhanced IDE (EIDE) or the Small Computer System Interface (SCSI).

IDE and SCSI used to be parallel which is when multiple bits are sent over multiple paths which required precise timing as transfer rates increased.

**PATA (Parallel ATA or Parallel IDE):** Support only two devices while SCSI parallel does support more they are slow.

**SATA:** A serial interface in which one bit moves at a time and the SCSI variant is SAS. They are much smaller.

Most drives in laptops and other devices are being replaced with M.2 which allows attaching modules of various sizes and is specifically suited for mobile devices.

### Integrated Driver Electronics

This is used for many types of internal devices such as Tap, Zip, and Optical.

Older IDE/EIDE used PATA with 40-pin cables that connected the hard drives to an adapter and transferred 16 bits of data at a time.

**SATA 1:** Original Transfer rate at 1.5 Gb/s

**SATA 2:** Newer but the transfer rate is 3 Gb/s

**SATA 3:** Maximum Speed at 6 Gb/s

SATA connects through a host and is point-to-point unlike traditional parallel IDE

Internal SATA commonly uses 15-pins so the Molex is dropped.

Internal cables are limited to 3.3 feet and is more likely to become unplugged different mechanisms exist such as the L shape for hard-to-reach places, standard, and even the locking type.

**eSATA:** this provides external devices connectivity with more shielding and is faster than USB 2.0 and 3.0 and most firewire but no power is provided and can only reach up to 6.56 feet.

### PATA Physical Installation

PATA allows for two storage devices to connect to a singular motherboard connector in a master slave configuration.

PATA devices are configured using jumpers. Cable select replaced this and the device is automatically configured.

### SATA Physical Installation

There is no master/slave or cable select or even jumpers. In most cases you would only have to plug in the power and serial connector.

Some manufacturers if installing an eSATA drive require the UEFI to be configured for it.

Drives of all type have to be mounted to communicate with a system.

Hard drives and SSDs usually have an auto-detect and go through the Advanced Host Controller Interface.

## Hard Drive Preparation Overview (but ONLY look for the following definitions: cluster, sector, cylinder)

**A Cluster:** This is the smallest amount of space reserved for one file and is made up of sectors and each system sets aside one cluster as a minimum for every file.

## Fault Tolerance

This mainly has to do with drive arrays through Redundant Array of Independent Disks (RAID) and allows reading from and writing to multiple hard drives for larger storage areas.

Fault tolerance itself is the ability to continue functioning even after a hardware or software error.

You have to make sure your RAID drivers are in use and your BIOS/UEFI supports the RAID configuration you want. There are various types such as RAID 0, 1, 0+1, 1+0, and 5

**Raid 0:** Also called disk striping without parity. Data is alternately written on two or more hard drives but does not protect data when a hard drives fails but improves performance.

**RAID 1:** This is disk mirroring and uses two or more hard drives as a disk controller the same data is written to two drives if one fails it goes to the other but it is slow.

**RAID 0+1:** A striped and mirrored set requires four drives as a minimum with an even number of disks. It creates a second striped set to mirror a primary striped set of disks. There is a slight degradation when righting but can read quickly.

**RAID 1+0:** Similar to 0+1 but is a mirrored and striped set that also requires four drives.

**RAID 5:** This is disk striping with parity and writes data to three or more hard drives and data can be rebuilt quickly if it fails on another.

# Secondary Storage

Seek time - Time taken to move the read/write head to required track/cylinder

(includes start-up and settle-down times). Average seek times are 5-10ms.

Latency time - The time taken for the disk to spin around so that the required sector

is under the head. Hard disks range in rotation speeds from 5,400 – 10,000+ rpm

That means that there is low latency.

Transfer time - Time taken to perform the data transfer between disk and main

memory

# Storage Methods

### Contiguous Allocation

The file allocation table stores, for each file, its starting block and length.

# Questions

**Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.**

While I do like local storage when possible for speed and maintenance it is not always practical for myself as I am away too often and maintaining the drives, connectivity to machines from distant areas is difficult as software would need to be configured properly, maintaining security myself is a bit of a hassle.

Cloud storage does cost money, but I do use it quite a bit.

For linked-list allocation, each file block on disk is associated with a pointer to the next block.

Segment-based allocation uses a segment table to allocate multiple regions of contiguous blocks. The file header points to a table of begin-block and end-block pairs

Indexed allocation uses an index to directly track the file block locations. A user

declares the maximum file size, and the file system allocates a file header with an array of pointers big enough to point to all file blocks.

**Have you encountered RAID in the past? Based on the resilience/performance tradeoffs, which level of RAID do you prefer?**

I have not encountered any form of RAID arrays or resilience in the past and I think RAID 5 would suit my needs the best since it has striping with parity, but it does take more disks and things can be rebuilt quickly. If I were to choose another I would chose RAID 1+0. I am more for resilience than performance as losing data can cost millions.