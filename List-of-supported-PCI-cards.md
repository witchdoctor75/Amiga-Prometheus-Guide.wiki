1
How to setup your Prometheus PCI Bridge with Firestorm firmware.
This is bit of documentation for how to setup your Prometheus PCI bridge with the prometheus.library and different supported PCI cards.
The main goal is to be able to use a Voodoo3 or Radeon and PCI-PPC card for Warp3D and/or WarpOS software.
The cards that are used for this documentation are:
-Voodoo3 3000
-Radeon 9200/9250
-S3ViRGE/DX 86C375
-Realtek RTL8139 NIC
-Realtek RTL8029 NIC
-SoundBlaster LIVE! CT4780
-PCI PPC carrier with PrPMC8005E-1259 (Apocalypse) module
There are more PCI cards that can be used but I don’t have them and therefore these are not discussed.
-NEC USB
-Permedia2
-other cards
What can the PCI cards do and where you can use them for.
Voodoo3 3000
-RTG
-provide DMA memory for PCI cards that need DMA memory
-Warp3D PPC and WarpOS with PCI-PPC card
-Warp3D 68k
Uses: prometheus.library
prometheus.card
3dfxVoodoo.chip
Prometheus monitor driver
2
Radeon
-RTG
-WarpOS with PCI-PPC card
Uses: openpci.library
Radeon.card
Radeon monitor driver
S3ViRGE
-RTG
-provide DMA memory for PCI cards that need DMA memory
Uses: prometheus.library
Prometheus.card
S3ViRGE.chip
Prometheus monitor driver
Please note! The S3ViRGE cards will only work with Picasso96 V3.3.1 and up. It may work on earlier Picasso96 V3 versions but could only test with V3.3.1 and up.
Does not work with Picasso96 V2.x.
RTL8139 NIC
-Network
Card needs DMA memory so you also need a Voodoo3 or S3ViRGE card installed.
Uses: openpci.libary
openpci_8139.device
openpci_8139_0.config
RTL8029 NIC
-Network
Uses: prometheus.library
prm-rtl8029.device
SoundBlaster Live! CT4780
-AHI audio
Card needs DMA memory so you also need a Voodoo3 or S3ViRGE card installed.
Uses: openpci.libary
and everything in TheTree that’s marked with AHI_SBLive!
3
Please note! Not all SoundBlaster Live! cards work.
You have the best chance if the card has a CREATIVE EMU10K1 chip.
PCI-PPC with Apocalypse or Ragnarok module
-Voodoo3 or Radeon necessary
-with Voodoo3 Warp3D and WarpOS
-with Radeon WarpOS
Uses: powerpc.library
prometheus.library
StartPPC
InitPPC
With the Voodoo3 you also need:
3dfxVoodoo.chip
Prometheus.card
Prometheus monitor driver
Warp3DPPC.library
W3D_Picasso96_PPC.library
W3D_AvengerLE_PPC.library
W3D_AvengerBE_PPC.library
With the Radeon you also need:
openpci.library
Radeon.card
Radeon monitor driver
DO NOT USE Thor’s openpci68k from Aminet.
DO NOT USE Prometheus drivers that are in older P96 versions.
DO NOT USE the Voodoo, Radeon or S3ViRGE driver that are in newer P96 versions.
4
All the drivers that are used are in the Prometheus_Drivers.lha archive.
For convenience in the TheTree.lha archive are all files in the correct locations and drawers. You can extract it to the RAM drive and then copy the files you need.
Best is to start with a clean AmigaOS 3.9 or 3.2.x install.
You will also need:
MMULIB Download the latest from Aminet.
MUI Download Mui38USR from Aminet.
AHI Included is AHI_SBLive!.lha. This contains all the AHI and driver files for
the SoundBlaster Live!.
Picasso96 Included P96 V2.0 from Aminet. You can use your own P96 version but do not use the Prometheus drivers from older versions and do not use the Voodoo, Radeon and S3ViRGE drivers from newer version.
For the S3ViRGE you can use the S3ViRGE.chip from P96 V3.3.1 and up.
To ad DMA memory open the Prometheus monitor tooltype and ad the line:
DMASIZE=512k
That should be enough for most cards, 2048k is MAX.
