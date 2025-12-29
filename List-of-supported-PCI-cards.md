
***
# Supported PCI Cards and their use

## The cards that are used for this Wiki

* [Voodoo3 3000](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#voodoo3-3000)
* [Radeon 9200/9250](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#radeon)
* [S3ViRGE/DX 86C375](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#S3ViRGE)
* [Realtek RTL8139 NIC](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#rtl8139-nic)
* [Realtek RTL8029 NIC](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#rtl8029-nic)
* [SoundBlaster Live! CT478](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#soundblaster-live-ct4780)
* [PCI PPC carrier with PPC module](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/List-of-supported-PCI-cards/#pci-ppc-carrier-with-ppc-module)

There are more PCI cards that can be used but I don’t have them and therefore these are not discussed.
* NEC USB
* Permedia2
* other cards

## What can the PCI cards do and what you can use them for

### Voodoo3 3000

Used for:
* RTG
* provides DMA memory for PCI cards that need DMA memory
* Warp3D PPC and WarpOS with PCI-PPC card
* Warp3D 68k

Uses: 
* prometheus.library
* prometheus.card
* 3dfxVoodoo.chip
* Prometheus monitor driver

### Radeon

Used for:
* RTG
* WarpOS with PCI-PPC card

Uses: 
* openpci.library
* Radeon.card
* Radeon monitor driver

### S3ViRGE

Used for:
* RTG
* provides DMA memory for PCI cards that need DMA memory

Uses: 
* prometheus.library
* prometheus.card
* S3ViRGE.chip
* Prometheus monitor driver

Please note! The S3ViRGE cards will only work with Picasso96 V3.3.1 and up. It may work on earlier Picasso96 V3 versions but could only test with V3.3.1 and up.

Does not work with Picasso96 V2.x.

### RTL8139 NIC

Used for:
* Network

Card needs DMA memory so you also need a Voodoo3 or S3ViRGE card installed.

Uses: 
* openpci.libary
* openpci_8139.device
* openpci_8139_0.config

### RTL8029 NIC

Used for:

Network

Uses:

* prometheus.library
* prm-rtl8029.device

### SoundBlaster Live! CT4780

Used for:
AHI audio

Card needs DMA memory so you also need a Voodoo3 or S3ViRGE card installed.

Uses: 
* openpci.libary
* and everything in [The Tree](https://github.com/witchdoctor75/Amiga-Prometheus-Guide/wiki/Example-of-your-filesystem#the-tree) that’s marked with AHI_SBLive!

Please note! Not all SoundBlaster Live! cards work.
You have the best chance if the card has a CREATIVE EMU10K1 chip.

### PCI-PPC Carrier with PPC module

The following cards have been tested and working with Prometheus:

* Apocalypse PrPMC8005E-1259
* Ragnarok PrPMC8150-4371
* Sonnet Crescendo 7200

The Apocalypse is an MPC7410 CPU clocked at 400-500 MHz with up to 512MB RAM and 1-2MB L2 Cache.\
The Ragnarok is a board with 750fx CPU at 700-800 MHz (can be overclocked) with up to 512MB RAM and 512kB L2 Cache and\
Sonnet Crescendo 7200 is an accelerator card for PowerMacs based on the 750 CPU clocked at 400-500 MHz with 3x RAM slot that can add up to 768MB of RAM. The Sonnet crescendo is a stand alone PCI card so it doesn't need a PCI carrier card. **Please be aware of the many variants with different Mac specific busses that obviously should not be attempted to be used on the Prometheus PCI bus!**

When choosing the PPC card one needs to keep in mind that the Buster chip on your Amiga greatly limits the bus capabilities of the PPC cards.

Used for:
* WarpOS and Warp3D with Voodoo3
* WarpOS with Radeon

Voodoo3 or Radeon configured as P96 RTG card and working is a requirement for PPC to work

Uses: 
* powerpc.library
* prometheus.library
* StartPPC
* InitPPC

With the Voodoo3 you also need:
* 3dfxVoodoo.chip
* Prometheus.card
* Prometheus monitor driver
* Warp3DPPC.library
* W3D_Picasso96_PPC.library
* W3D_AvengerLE_PPC.library
* W3D_AvengerBE_PPC.library

With the Radeon you also need:
* openpci.library
* Radeon.card
* Radeon monitor driver

**DO NOT USE Thor’s openpci68k from Aminet.**

**DO NOT USE Prometheus drivers that are in older P96 versions.**

**DO NOT USE the Voodoo, Radeon or S3ViRGE driver that are in newer P96 versions.**

Best is to start with a clean AmigaOS 3.9 or 3.2.x install.

You will also need:
* MMULIB Download the latest from Aminet.
* MUI Download Mui38USR from Aminet.
* AHI Included is AHI_SBLive!.lha. This contains all the AHI and driver files for the SoundBlaster Live!.

Picasso96 Included P96 V2.0 from Aminet. You can use your own P96 version but do not use the Prometheus drivers from older versions and do not use the Voodoo, Radeon and S3ViRGE drivers from newer version.

For the S3ViRGE you can use the S3ViRGE.chip from P96 V3.3.1 and up.
To add DMA memory open the Prometheus monitor tooltype and ad the line:

`DMASIZE=512k`

That should be enough for most cards, 2048k is MAX.
