# A Guide To Amiga Prometheus

## The setup I used for this guide

* Amiga A4000 Rev B
* SuperBuster 11
* 2 MB Chip RAM
* BFG6090 with 060 @100MHz + 128MB
* Voodoo Witch (Voodoo 3 3Dfx equivalent) 16MB PCI
* Realtek RTL 8139 10/100Mb NIC PCI
* ICYPLD
* 48x12x50 CDRW IDE
* CF Card 16GB with CF to IDE
* Prometheus Firestorm Daughterboard
* AmigaOS 3.2.2 ROMs

## Software Required

Operating Systems tested on OS3.2.2.1 (and previously with similar software stack on OS 3.9 with 3.1.4 ROMs)


**Guide to installation (Assuming hardware is properly installed)**

### AmigaOS 3.2

Start by installing Amiga OS 3.2 from its CD ROM


### MMU and Configuration

For BFG9060 cards, there is a config line required to get the BFG9060 to work correctly due to not having any AutoConfig).

Notes on BFG9060 config setup with MMUlibs (included in OS 3.2):

Add the following line to the MMU-Configuration found in ENVARC:MMU-configuration:

`SetCacheMode from 0x08000000 size 0x08000000 Valid CopyBack`

Also you need the following to optimize your Chip Mem (assuming 2MB of Chip):

`SetCacheMode from 0x00000000 size 0x00200000 CacheInhibit NonSerial Imprecise`

Caching of Z3 is now enabled. Use a tool like ShowConfig to see the address spaces of your Z3 Cards

Zorro space used by the Sonnet needs to be marked as CacheInhibit. If it isn't, it will not work correctly.

`SetCacheMode from 0x40000000 size 0x20000000`

RAM-Cards, like BigRam or the Z3-Fastlane could not be cached and lost a lot of performance. You can enable caching for them via mmu.library now:

`SetCacheMode from {base} size {size} Valid CopyBack`

If you have Z3-IO cards you want to disable caching.

`For SetCacheMode from {base} size {size} CacheInhibit NonSerial Imprecise`


### OpenPCI

Open the OpenPCI archive and copy openpci.library into LIBS:

### Picasso96 
Install Picasso96 software. Version 2.1b Is recommended but people had also success with rev E too.

Select Cybervision 64/3D as the graphics card. This for both a Voodoo3 or Permedia2 card.

Unarchive the Prmlibs.lha file and copy over the Voodoo.chip and Prometheus.card files to LIBS:Picasso96. Copy over the Prometheus.library to LIBS:

In Devs:Monitors rename the Cybervision Monitor file to Prometheus. Then Right click the Icon and add to the `Tool Types` the following: `DMAsize=2048k`. Also change the boardtype option from `Cybervision` to `Prometheus`.

Restart the Amiga.

In Prefs P96Prefs or Picasso96 mode setup and attach the Prometheus Card (Voodoo3 card) and then setup and test your Graphics modes. Once happy Save and reboot.

In `Prefs:ScreenMode` pick the Prometheus Graphics mode you want. You should now have a working RTG graphics Workbench.

### Prometheus support

Install PrmScan and execute it from the CLI in order to enumerate the PCI cards on your Prometheus. At this point you should be able to see your graphics card and the Network card.

### SonnetLibrary

Create `LIBS:PPC directory`
Unarchive the SonnetLibs and from `libs_175beta` copy its content into `LIBS:PPC`
Then copy StartPPC and getinfo from `C:` to `SYS:C` and make sure that you tick `Script `in its properties

If you have a Ragnarok you can copy the executables of tools750fx into `SYS:C` also. These tools allow you to get more info from your Ragnarok and also set its clock speed in case you want to under/over clock it.

Now open the CLI and try the following (from StartPPC):
`Assign LIBS: LIBS:PPC ADD`
`initPPC`
`getinfo`

If you did not get an error message and you got an output similar to the following, then congratulations, you woke up your PPC!

### Warp3D

Download Warp3D ver 4.2a from [aminet](https://aminet.net/package/driver/video/Warp3D-4.0) Install it with all the default options except from choosing Avenger/Voodoo3 option when asked about graphics cards.

Run the ppc_grears tests to confirm functionality (having issues at the moment - need to iron out)

Networking

1. Install MiamiDX or Roadshow or AmiTCP (tested with AmiTCP)

2. Create a folder Networks in` DEVS:` if it doesn’t already exist. Then Copy the openpci_8139.device driver file from the archive into this area.

3. In Prefs:Env-Archive/OpenPci copy over the file openpci_8139_0.config. You can edit this file to set up the speed of the Network card connection. 0 = Auto. 4 = 100MB Full Duplex. I’ve used the setting “4”. You can also use “0” but I have been reading that it can slow the system down.

4. Add the interface accordingly for your TCP Stack. Specifically for the AmiTCP:
go to `AMITCP:db/interfaces` and add the following line:
`8139   DEVS:Networks/openpci_8139.device unit=0`


### Sound

For sound, it is preferable to use AHI. In this case Version 4.18 is preferable. This can be downloaded for free off Aminet:
Link: http://aminet.net/package/driver/audio/ahiusr_4.18

I am not using a Sound Blaster

### ICYPLD (Optional)

TBD

## Known issues:

On power up of the Amiga workbench if you get `Card_init: No memory for DMA` then check the Prometheus monitor file has the DMAsize=2048k (the k on the end is not a typo, has to be included in the line).


### PPC cards and Firebird:


It appears the Prometheus Firebird has issues with the Killer K1 and M1 boards:

"WARNING: Timings on the Prometheus seem not so tolerant. K1/M1 cards do not work with the Prometheus and Warp3D (bus errors)"

I have tried in the past and the PPC started up. I could play some WOS/PPC games but others would crash the amiga.

## References

Basic Guide on Setting up a Prometheus (Firebird) Daughterboard on A3000 and A4000 now here on Amibay - https://www.amibay.com/threads/basic-guide-on-setting-up-a-prometheus-firebird-daughterboard-on-a3000-and-a4000-now-here-on-amibay.2446084/

Sonnet 7200 Project - https://github.com/Sakura-IT/SonnetAmiga 

Sonnet first time installation guide - https://github.com/Sakura-IT/SonnetAmiga/wiki/Sonnet-first-time-installation-guide 

- Thors MMULibs Link: https://aminet.net/package/util/libs/MMULib (Please Note: ThorsMMU Libs contain special configuration files to help older Accelerators to work correctly. There is nothing from what I see to stop you using the older CPU Libs. But when I put this guide together I did use Thors Libs. Your Mileage May vary). With OS3.2 I am using the built-in MMU Libs.

- Prometheus Libraries and Drivers (Prmlibs.lha) Link: https://eab.abime.net/showthread.php?t=76633 

- OpenPCI Libraries and Drivers (Network Card - openpci-rtl8139) Link: http://bvernoux.free.fr/DevPCI.php#drivers

- picasso96 (P96) Link (Free old version): https://aminet.net/package/driver/video/Picasso96

- P96 (New paid for version from Inidivdual Computers): https://icomp.de/shop-icomp/en/shop/product/p96-rtg-software-not-logged-in.html

- MUI (3.8 OR 3.9). Link: https://www.ibrowse-dev.net/download.php (Note: 3.9 can cause stack issues with Posiedon USB, to get around this download StackAttack Link Here: https://aminet.net/package/util/boot/StackAttack2 ).

- Miami DX or Roadshow (MiamiDX is now Free, Roadshow is a Payable software for download)

Roadshow Link: http://roadshow.apc-tcp.de/index-en.php
