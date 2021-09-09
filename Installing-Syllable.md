# Installing From the Basic CD

Installing Syllable from the Premium CD or Basic CD is a snap.

First, make sure you have a hard drive – or a partition of a hard drive – available to install Syllable on.

What's a partition? Hard drives can be split up into separate pieces called partitions. Each partition can be formatted and used as though it were a separate hard drive. So, you could have a 60 GB hard drive with three partitions on it; one 20 GB partition for Windows, another 20 GB partition for Linux, and of course a 20 GB partition for Syllable.

Then, insert the CD in the computer's CD-ROM drive and reboot. The computer should boot and display the Syllable Installation Menu.

If the CD does not boot, this is likely because the computer does not read the CD-ROM before booting from the hard drive. Reboot again and press the key or keys to access your BIOS (look on the screen for a message that explains how to do this; different BIOS manufacturers use different keys, though the most common ones are Del, F8, and F10). Once you're viewing the BIOS, navigate until you find the section that deals with the boot sequence. Change the boot sequence (again, the exact procedure for doing this varies widely by manufacturer) so that the CD-ROM drive is booted before the hard drive is booted.

## Installing Syllable
Once you're in the Syllable Installation Menu, press any key to bypass the main screen.

First, you'll need to choose the hard drive and partition on which you want to install Syllable. The Installation Menu will display a list of partitions; just type the name of the partition on which you want to install Syllable. This partition will then be formatted (all data on it will be erased, and it will be set up for Syllable). Syllable will then install its files onto the newly formatted partition.

But wait! You're not done yet.

## Installing GRUB
Once Syllable is installed, you'll still need to install GRUB, which lets you boot into Syllable. To do this, reboot with the CD still in the drive. When you get the GRUB boot menu, press the C key and you'll be presented with a GRUB menu.

To set up GRUB, you'll need to figure out two numbers at this point: the hard drive number and the partition number for Syllable. If you installed on hda (the first hard drive in the computer), the hard drive number is 0. If you installed on hdb, the hard drive number is 1.

Similarly, if you installed on the first partition on the hard drive, the partition number is 0. If you installed on the second partition, the number is 1, and so on.

To install GRUB, you need to enter the following two commands, which assume that you're installing on the first partition of the first hard drive (hd0,0). If you were installing on the third partition of the second hard drive, you'd use (hd1,2).

Type the following commands at the GRUB menu:

    root (hd0,0)
    setup (hd0,0)

You should see something like this:

    grub> root (hd0,0)
    Filesystem type is afs, partition type 0xeb
    
    grub> setup (hd0,0)
    Checking if "/boot/grub/stage1" exists... yes
    Checking if "/boot/grub/stage2" exists... yes
    Checking if "/boot/grub/afs_stage1_5" exists... yes
    Running "embed /boot/grub/afs_stage1_5 (hd0,0)"...  19 sectors are embedded. succeeded
    Running "install /boot/grub/stage1 (hd0,0) (hd0,0)4+19 p (hd0,0)/boot/grub/stage2 /boot/grub/menu.lst"... succeeded
    Done.
    Now remove the CD and reboot. Syllable should boot correctly.

#### Comments:
> I had Lilo installed as the boot loader before I installed Syllable. The Lilo boot loader is still trying to boot the system (but there is no Linux kernel for it to load).

> Install grub overtop if you can I would geuss.. disable your harddrive as a boot option put your CD first,, could be mistaken but if you isntall grub overtop this should do it.. (I'm geussing)

> My experience is that when installng on a windows hd and using grub, is that grub always ruins the win bootrecord, whether grub is installed in the mbr or a non-win partition. I'd like to use syllable but daren't because of grub.

> If you are worried about Grub killing your hard drive then install Syllable on an Emulator. I use Qemu, but I hear there is a free version of VMWare now.

> I have tried installing from the Premium CD. I get thru to the stage where it asks me if I need to create a Syllable partition and I select "yes". System then responds and says that I now need to format that partition for use with Syllable. It sacns the partitions and file systems but then comes back with nothing NADA under the Partition data. I have nothing to select. What am I doing wrong?


## Installing in VMware

### Does Syllable run in VMware version x?
Syllable (as of 0.6.0) runs in VMware 3.2 and 4.0 for Linux, and VMware 3.0 for Windows. It also runs on Vmware Player for linux and windows. This makes it more likely that it also runs in 3.2 and 4.0 for Windows and 3.0 for Linux. AtheOS (which Syllable is based on) runs in VMware 2.x, so it is likely Syllable also runs in VMware 2.x. If you have information about Sylable running or not running in specific VMware versions, please mail Daniel

### Where can I get a VMware image with Syllable already installed?
There is a base install Syllable image pre-installed in a Vmware Player image available at [fprintf.net](http://fprintf.net). In addition, there is a Syllable image with developer tools in VMware 4 at [syllable.halebob.org](http://web.archive.org/web/20060110043550/http://syllable.halebob.org/). Another place for recent VMware images is www.cilinder.be/syllable.

### Why is my screen messed up in Syllable?
VMware 3.2 (and possibly other versions) seem to have problems with the Syllable VESA driver. The only resolution known to work in all situations is 1024x768 with 32 bits per pixel. Some other resolutions are reported to work with some video card/driver combinations of the host OS.

### Why won't Syllable boot in VMware? The boot disk does.
VMware assumes that its Guest OSs do not use memory beyond a certain address (0xf7ffffff). Ordinarily, Syllable does use this region, which causes it to not boot in VMware. There is a kernel parameter (which the boot disks already have) work-around for this. The parameter is "uspace_end=0xf7ffffff", which needs to be on the end of the kernel line in "/afs/boot/grub/menu.lst".

Alternatively, you might need to disable DMA. To do this, at the GRUB prompt, hit **E**, then move down to the line that starts:

    kernel=
Hit **E** again to edit that line and add:

    enable_ata_dma=false
Press **Enter**, then **B** to boot with the modified configuration.

### Why is everything so slow?
Recent versions of Syllable have a real ATA driver for hard drives. This driver does not work well with VMware, and runs extremely slowly. The solution is to use the BIOS driver, rather than the ATA driver. Change your GRUB boot menu to something like this (changing partition information to match your install):

    kernel /atheos/sys/kernel.so root=/dev/disk/bios/hda/0 hda=bios ata0=disable ata1=nodma uspace_end=0xf7ffffff
    module=/atheos/sys/drivers/fs/afs
    module=/atheos/sys/drivers/dev/disk/bios
Note that this will still allow the CD to work, as long as it's a secondary master (which is the default for VMware). The kernel line should be one line.

Another approach (tested under VMWare 4.5.2 and Syllable 0.5.4) is to use the ATA driver with this kernel line:

    <filename>kernel /atheos/sys/kernel.so root=/dev/disk/ata/hda/0 uspace_end=0xf7ffffff enable_ata_dma=false</filename>

### Does Syllable support the AMD PCNET network card in VMware?
Theoretically, yes. There is a driver for this card included with Syllable. There are reports that it does not work with VMware 3.2 for Linux. There are reports that it does work on VMware 3.x for Windows. YMMV.

### What about NAT?
There are reports that Syllable 0.5.1 that has an Ethernet connection using NAT works in VMware.

### The install hangs because of DMA
Try adding \"enable_ata_dma=false\" at the end of the kernel line in Grub (use the \'e\'dit option). Worked for me, VMWare 4.5.0, Syllable 0.5.4. -jd

### The install hangs booting GRUB
When you set up the partition, start at sector 63. GRUB eeds some space after byte 512. It's best to start the first partition somewhere later, though it should not be more than 1 megabyte. When the CHS setting of the harddisk is x/255/63, cylinder 1 starts at 8 MB, which is a good choice.

## Installing in Virtual PC

Q: Does Syllable work in Connectix Virtual PC (version 3, 4, or 5)?
Short answer: Not yet. The install freezes.

In earlier versions of Syllable, A BIOS limitation seems to halt an untar. Everything else functions correctly and as expected.

All versions of VPC have notable differences, particularly between 3.x and the others. VPC 3 seems to have the best support for generic PC compatability (i.e., not just for Microsoft products). If you want to get Syllable to boot from GRUB in the MBR, you will probably end up using version 3 to make a final distributable image.

The normal diskette boot to install works great. Get the diskette images for use with VPC from:

http://agentm.perlmonk.org/projects/SyllableVPC/SyllableBootDiskettes.sit.hqx

Here are some quick instructions to get to the point of failure yourself:

1. Set up the disks. Make a new "Syllable" configuration and create a new hard drive image for it using the Disk Assistance ("Windows, Linux, Other, etc." – the drive type is irrelevant since it will be overwritten anyway). At least 500 MB is recommended for a developer's installation. VPC comes minimally with DOS (or once long ago, Linux), so you can download the base-syllable...tar.gz file onto the FAT partition you normally use or you'll have to make one of those, too. Syllable will be able to access the FAT partition later. In the Settings, set Drive 1 to the new and empty Syllable disk and Drive 2 to the FAT drive.

2. Boot into the Syllable installation shell – just like the generic install. You'll need, of course, the disk images that I mention above. You will not need nor use a real disk drive. You can drag the boot diskette images onto the disk icon in the toolbar to "insert" it. You pretty much just drag on diskette 1, restart the virtual machine, drag on diskette 2 when prompted, dragon on diskette 3 when prompted, then click **OK**. The shell will fire up in a matter of seconds.

3. See shells. If you've followed the instructions, `/dev/disk/bios/hda/0` is the empty Syllable hard drive and `/dev/disk/bios/hdb/0` is the hard drive with the FAT partition.

Now,

    $ format /dev/disk/bios/hda/0 afs Syllable
    $ mkdir dos
    $ mkdir afs
    $ mount /dev/disk/bios/hda/0 afs
    $ mount /dev/disk/bios/hdb/0 dos
    $ cd /afs
    $ tar -zvxpf /dos/base-syllable...tar.gz (use the Tab key for auto-completion)

Now here's the trouble! No matter which version of VPC you'll use, kernel options you'll try, or memory adjustments you'll make, the tar write will block on 6 MB of hard drive writes (according to VPC 5's stats). The untar'ing just blocks forever on syllable/Documentation/gui/classos_1_1NodeMonitor-members.html (let agentm@cmu.edu know if this is not the case for you). The system does not freeze. You can resize the shell window, move the mouse, etc., yet nothing progresses beyond this. Obviously, this has something to do with a limitation in the BIOS hard drive access.

Send mail to the syllable-developer mailing list if you can get beyond this. Currently, AgentM's efforts involve stripping down the base-syllable...tar.gz for essential components to get beyond the evil NodeMonitor documentation.

## Installing in QEMU

Installing in [qemu](http://fabrice.bellard.free.fr/qemu/) is exactly as installing from a basic or premium cd, with one exception: you MUST turn off ata dma. To do that:

1. At the grub menu, press the **E** key.
2. Press the down arrow once until the kernel=... line is highlighted.
3. Press the **E** key again.
4. Type: enable_ata_dma=false
5. Press the **Enter** key.
6. Press the **Esc** key.
7. Press the **B** key to start the boot process.
8. When the installer asks if you want to view, edit, or install the menu.lst, edit it and disable DMA.

## Installing on VIA Eden Thin Client

Henrik Isaksson installed Syllable on a "thin client" equipped with a VIA [Eden ESP](http://www.via.com.tw/en/products/processors/eden-esp/) running at 300 MHz and a 64 MB Compact Flash card as a hard drive. Here's how he did it:

1. Borrow a Flash card to USB adapter, copied all necessary system files to the Flash card from a working Syllable installation.
2. Put the Flash card in the thin client.
3. Boot GRUB from an USB memory stick.
4. Install GRUB on the Flash card:

    root (hd1,0)

    setup (hd1)

5. Remove the USB stick.
6. Reboot and change the boot device in BIOS to the Flash card.
7. Reboot. Screen says GRUB GRUB GRUB GRUB GRUB GRUB GRUB GRUB GRUB GRUB GRUB... and so on.
8. Reboot. Change boot device to USB. Reinsert USB memory.
9. Reboot. GRUB loads.
10. Edit GRUB menu to boot from the Flash card. Press **B** for Boot.
11. Syllable boots from the Flash card!!!! :o)

It seems GRUB doesn't like the Flash card.

#### Comments:
> Are you sure you reserved enough room at the beginning of the partition for GRUB to fit? When I've seen that GRUB GRUB GRUB problem that was usually the culprit.