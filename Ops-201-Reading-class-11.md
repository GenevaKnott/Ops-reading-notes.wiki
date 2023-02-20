### Data Restoration, Startup Repair, and Secure Disposal

**Dariks Boot and Nuke is a free data destruction program to completely erase files on a hard drive and can only run while the operating sytem is not in use**

[How to Erase a Hard Drive Using DBAN](https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148)

+ This article walks you through using DBAN from downloading to burning it to a bootable device. 

Steps include:

+ Download the DBAN Program
+ Save DBAN ISO file to your computer
+ Burn DBAN to a disc or USB device
+ Restart and boot the DBAN disc or USB device
+ Choose an option from the DBAN main menu
+ Start using DBAN with Quick Command

**DBAN Commands and Data Sanitization Method**
In bold are the commands DBAN supports, followed by the data sanitization method they use:

**dod** - DoD 5220.22-M

**dodshort** - Same as dod except only 3 passes are run instead of 7

**ops2** - RCMP TSSIT OPS-II

**gutmann** - Gutmann

**prng** - Random Data

**quick** - Write Zero

+ Wipe hard drives with interactive mode
    +   customize how DBAN will erase files

    + Erase all files: restart this walkthrough at Step 4, and be sure to choose the F3 key.

    + Pressing the J and K keys will move you up and down a list, and the Enter key will select an option from a menu.

    + Pressing the P key will open the PRNG (Pseudo Random Number Generator) settings.

    + M lets you choose which wipe method you want to run.

    + V opens a set of three options: to disable verification entirely, turn it on for the last pass only, or set it to verify the drive is empty after each pass has finished.

    + Choose how many times the chosen wipe method should run by opening the Rounds screen with the R key, entering a number, and pressing ENTER to save it

    + Move up and down the list with the J and K keys, and press the Space key to select/deselect the drive(s). The word wipe will appear to the left of the drive(s) you choose.

    + DBAN will erase the hard drive and then you must verify success




[SSD Data Recovery Best Practices](https://www.n-able.com/blog/ssd-data-recovery-best-practices)

+ Common indicators that your SSD may be approaching its read/write cycle limit or is experiencing physical issues:
    +   **“bad blocks”**—storage segments that, through memory corruption or physical damage, impede data storage and retrieval functions.
        + SSD suffering key symptoms. Saving, reading, and moving files may result in failure; active applications may operate slowly or frequently crash; the user may receive prompts to repair the file system; and general performance may steadily decrease, especially when handling large files.

        +  best course of action is to run software that searches for physical defects

        + if detected back up essentials

+ File system repair. If a computer or file system requires repair but physical defect software shows no damage, this could indicate an issue with the connector port.

+ Crashing. If a computer crashes while booting up but seems to work normally after several reboots, the SSD is probably failing

    + run software to assess the performance and health of your SSD, or reinstall your OS after you’ve cleared data on the partition set

+ Read-only mode- possible for SSDs to cease functioning except in read-only mode. SSD will not operate except to perform read-only functions, the drive is most likely corrupted

How do you fix a failed SSD 

+ physical problem like hardware damage or degraded flash cells, the SSD may need to be replaced

+ dysfunction derives from a logical error—bad blocks, software malfunctions, malware, outdated firmware

    + Formatting the drive and redownloading the operating system.

    + Power cycling the SSD. If the SSD drive becomes corrupted through power failure, this method may be the solution. First, unplug the SATA data cable, but leave the power cable in. Leave the power on for half an hour, then turn it off for 30 seconds. Turn the power back on again for another half hour. Finally, turn it off for another 30 seconds. Turn the power back on and reconnect the data cable. If power cycling has been effective, the SSD will be back up at this point.

    + Idling in the boot menu. This method is similar to power cycling, except that while the power is on during the half-hour intervals, the computer should be left to idle in the boot menu. On a PC, boot into BIOS and sit at the BIOS screen. On a Mac, get to the boot menu by turning on the computer while holding down the ALT key.

    + Updating SSD firmware.  When firmware is bad, it can affect the drive’s ability to access, read, and write data. Run a firmware update tool to check whether the SSD has the latest version. If it doesn’t, install it and wait to see if functionality (and data access) is restored. 

    + Updating drivers. In Windows, simply check the Device Manager, go to Disk Drives, and right-click the SSD to update the driver. After rebooting, you may be able to see the revived SSD.