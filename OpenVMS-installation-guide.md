Since AXPbox is still quite buggy and even installing the only operating system that works, OpenVMS, is tricky, here is a guide with some tips on how to complete the installation successfully.

## Obtaining the OpenVMS installation media

Currently you have only one option how to get the installation media for free, which is the VSI Community License program. Fill out the form [here](https://vmssoftware.com/services/community-license/) and you'll get an e-mail with login credentials to the VSI SFTP server. 

Login into the server and download the file named `ALPHA0842L1.ZIPEXE` from it. The name of the file and its format may confuse you, but although it's a self-extracting archive for OpenVMS Alpha, it can be extracted normally using `unzip` or an archive manager on any operating system, extracting `ALPHA0842L1.ISO` from it.

Alternatively if you have the `ALPHA084.ISO` from the now concluded HPE Hobbyist Program, you can use that (upgrade to 8.42L1 is possible if you decide to later).

## Building AXPbox

If you haven't build AXPbox already, we recommend you compiling with Clang for better performance. Also install SDL if you want to use the emulated Cirrus VGA adapter and libpcap if you want to use networking before building. Then you can configure and build AXPbox similarly to this:

```
$ mkdir build && cd build
$ cmake .. -DCMAKE_BUILD_TYPE="Release" -DCMAKE_C_COMPILER="clang" -DCMAKE_CXX_COMPILER="clang++" -DCMAKE_CXX_FLAGS="-O3 -march=native"
$ make -j$(($(nproc) + 1))
```

## Configuring AXPbox

Create a folder where the configuration file, the ROM files and the disk image will reside. For the purpose of this tutorial we'll also expect that the `axpbox` executable is in your `PATH`. Then change into this directory and invoke the configuration utility:

```
$ axpbox configure
We are now going to set up an initial configuration file for the Emulator.
This file will be saved as es40.cfg in the current directory.

For more detailed information to the current question, answer '?'.
Do you want to have a GUI? (none,SDL,X11) [none]:
```

It's better to install without GUI, since the keyboard emulation can be buggy.

```
How much RAM memory do you want to emulate? (32M,64M,128M,256M,512M,1G,2G,4G,8G) [256M]:
```

256 MB is enough for the installation of OpenVMS.

```
Where can the SRM ROM image be found? [rom/cl67srmrom.exe]:
```

You will download the SRM ROM image later, so you can just keep the defaults.

```
Where should the decompressed ROM image be saved? [rom/decompressed.rom]: 
Where should the Flash ROM image be saved? [rom/flash.rom]: 
Where should the DPR EEPROM image be saved? [rom/dpr.rom]:
How many CPU's do you want in the system? (1-4) [1]:
```

One CPU is enough for the installation - running with more can be buggy.

```
Do you want the ICACHE on the CPU's enabled? (yes,no) [no]: yes
```

icache tends to work well, therefore you can safely enable it.

```
What should the reported speed of the CPU's be in MHz? (10-1250) [800]: 
What telnet port should serial 0 listen? (1-65535) [21264]: 
What program should be started automatically for serial 0? [putty]:
What arguments should the program use to connect to the serial port? [telnet://localhost:21264]:
What telnet port should serial 1 listen? (1-65535) [21265]: 
What program should be started automatically for serial 1? [putty]: none
```

The first serial port is used as the system console. Using PuTTY for it is probably the best choice, since it handles OpenVMS without glitches. The second one isn't needed - it will be removed later.

```
Do you want a floppy controller in your system? (yes,no) [no]:
```

There's no use for the floppy controller.

```
Do you want to add any disks to the IDE controller? (none,0.0,0.1,1.0,1.1) [none]: 0.0
How should disk0.0 be emulated? (file,device,ramdisk) [file]: 
What file should disk0.0 use?: disk.img
Should disk0.0 be a disk or a cd-rom device? (disk,cd-rom) [disk]: 
Should disk0.0 be a read-only disk? (no,yes) [no]: 
Would you like to set a disk model number?: 
Would you like to set a revision number?: 
Would you like to set a serial number?:
```

Add the system disk to the IDE controller (the file will be created later).

```
Do you want to add any disks to the IDE controller? (none,0.1,1.0,1.1) [none]: 0.1
How should disk0.1 be emulated? (file,device,ramdisk) [file]: 
What file should disk0.1 use?: /data/installation-disks/VMS/ALPHA8.4/ALPHA0842L1.ISO
Should disk0.1 be a disk or a cd-rom device? (disk,cd-rom) [disk]: cd-rom
Would you like to set a disk model number?: 
Would you like to set a revision number?: 
Would you like to set a serial number?:
```

Add the installation ISO to the IDE controller (adjust the path to the file according to its location on your machine).


```
Would you like to add another PCI card to the system? (none,nic,scsi,wide scsi) [none]: 
Where would you like printer output to go?:
```

The configuration file is now generated (it is saved into the current directory as es40.cfg). You can now open it in your favorite editor and make some changes to it:

```
sys0 = tsunami
{
  memory.bits = 28;
  rom.srm = "rom/cl67srmrom.exe";
  rom.decompressed = "rom/decompressed.rom";
  rom.flash = "rom/flash.rom";
  rom.dpr = "rom/dpr.rom";

  cpu0 = ev68cb
  {
    speed = 800M;
    icache = true;
  }

  serial0 = serial
  {
    port = 21264;
    action = "putty telnet://localhost:21264";
  }

  serial1 = serial
  {
    port = 21265;
    action = "putty telnet://localhost:21265";
  }

  pci0.15 = ali_ide
  {
    disk0.0 = file
    {
      file = "disk.img";
      cdrom = ;
      read_only = false;
    }

    disk0.1 = file
    {
      file = "/data/installation-disks/VMS/ALPHA8.4/ALPHA0842L1.ISO";
      cdrom = ;
      read_only = true;
    }

  }

  pci0.7 = ali
  {
    mouse.enabled = false;
    vga_console = false;
  }

  pci0.19 = ali_usb
  {
  }
}
```

Remove the second serial (it's not needed for the installation and you would have to connect to it for AXPbox to start the emulation) and properly fill the "cd-rom" option values for the IDE drivers (i.e. `false` for the first one and `true` for the second one). At the end, your configuration file should look like this:

```
sys0 = tsunami
{
  memory.bits = 28;
  rom.srm = "rom/cl67srmrom.exe";
  rom.decompressed = "rom/decompressed.rom";
  rom.flash = "rom/flash.rom";
  rom.dpr = "rom/dpr.rom";

  cpu0 = ev68cb
  {
    speed = 800M;
    icache = true;
  }

  serial0 = serial
  {
    port = 21264;
    action = "putty telnet://localhost:21264";
  }

  serial1 = serial
  {
    port = 21265;
    action = "putty telnet://localhost:21265";
  }

  pci0.15 = ali_ide
  {
    disk0.0 = file
    {
      file = "disk.img";
      cdrom = ;
      read_only = false;
    }

    disk0.1 = file
    {
      file = "/data/installation-disks/VMS/ALPHA8.4/ALPHA0842L1.ISO";
      cdrom = ;
      read_only = true;
    }

  }

  pci0.7 = ali
  {
    mouse.enabled = false;
    vga_console = false;
  }

  pci0.19 = ali_usb
  {
  }
}
```

_TODO_