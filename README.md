# Computer Software DB for MiSTer — RCA COSMAC VIP

Collection of RCA COSMAC VIP software for the [MiSTer core](https://github.com/meauxdal/COSMAC-VIP_MiSTer/tree/dev). Source: COSMAC-VIP-1G1R-v2.2.zip.

Contains the source collection’s VIP binaries, Studio II programs adapted to VIP, CHIP-8, CHIP-8X and Super-CHIP files, organized by their supplied categories. The expanded development core supports these formats and up to 32 KiB RAM. Use the corresponding OSD loader and expansion settings; `.sc8` games need 32 KiB and boot3.rom, `.c8x` needs boot2.rom. The stable tester core has fewer features. BIOS/monitor ROM files and Experimental/Testing groups are retained in the original source ZIP. Compatibility of individual programs remains to be tested.

[CSDB on Internet Archive](https://archive.org/details/mister-csdb) hosts the software. The CSV lists each file, installation path, size and MD5 checksum.

### Installation

Add this section to `downloader.ini` on the MiSTer SD card and run MiSTer Downloader or Update All. If switching from OSGDB, replace its section for this system. The new software folder starts with `CSDB - `. Existing OSGDB folders may remain on disk.

```ini
[ajgowans/csdb-cosmacvip]
db_url = https://raw.githubusercontent.com/ajgowans/csdb-cosmacvip/db/db.json.zip
```
