# GTA Vice City Nextgen Edition - Complete Modding Guide

## Introduction

This comprehensive guide provides step-by-step instructions for installing GTA Vice City Nextgen Edition (VCNG) along with a carefully curated collection of essential mods. **GTA Vice City Nextgen Edition is a fan-made total conversion mod** that transforms GTA IV into a Vice City experience, recreating the classic 1980s Miami setting with enhanced graphics, restored content, bug fixes, and quality-of-life improvements.

**What VCNG is:**
- A **community-created total conversion mod** of GTA IV
- **Not an official Rockstar Games product**
- Recreates the Vice City experience using GTA IV's engine and assets
- Developed by passionate fans of the original Vice City

**What this guide includes:**
- Complete VCNG installation process
- 10 essential mods for optimal gameplay experience
- 4 optional enhancement mods for visual and gameplay improvements
- Detailed troubleshooting section
- Performance optimization recommendations

**Focus and Goals:**
- **Stability**: All mods are tested for compatibility and stability
- **Authenticity**: Enhancements stay true to the original Vice City experience
- **Performance**: Optimized for modern systems while maintaining classic gameplay
- **Bug Fixes**: Addresses major issues present in the base Next Gen Edition

**Limitations and Considerations:**
- Some mods require specific installation order for compatibility
- ZolikaPatch is mandatory for proper mod functionality (conflicts with FusionFix)
- Backup saves before installation as some mods may affect save compatibility
- Performance may vary depending on system specifications

## Legal Disclaimer

**IMPORTANT NOTICE**: This guide is provided for educational and informational purposes only.

**Requirements:**
- You **must own a legal copy** of GTA IV (Grand Theft Auto IV)
- GTA Vice City Next Gen Edition is a **fan-made total conversion mod** of GTA IV, not an official Rockstar product
- All mods and content must be downloaded from their respective official sources
- This guide does **not distribute any copyrighted game content**

**Copyright Notice:**
- GTA IV (Grand Theft Auto IV) is the intellectual property of Rockstar Games and Take-Two Interactive
- GTA Vice City Next Gen Edition is a community-created total conversion modification
- All mod creators retain rights to their respective modifications
- This guide provides installation instructions only - no game files are redistributed
- All referenced mods are community-created content available through official channels

**Liability:**
- The guide author is not responsible for any issues, damages, or consequences arising from mod installation
- Users assume full responsibility for modifying their game installations
- Always backup your game files before proceeding with any modifications
- Mod compatibility and functionality may vary across different system configurations

**Fair Use:**
- This guide falls under fair use provisions for educational documentation
- No commercial use or redistribution of copyrighted material
- Links provided direct users to official mod sources and creators

## Prerequisites

**System Requirements:**
- Windows 10/11 (64-bit recommended)
- DirectX 11 compatible graphics card
- 8GB RAM minimum (16GB recommended)
- 15GB free disk space
- Administrator privileges for initial installation

**Required Tools:**
- **Base Game**: Download from [nextgen.limited](https://nextgen.limited/)
- **OpenIV 4.1**: Use the included `openivsetup41.zip` installer (online installer, requires ~20MB download from OpenIV servers)
  - **Alternative**: Download from [GRY-Online.pl](https://www.gry-online.pl/download/grand-theft-auto-iv-openiv-v41-mod/z9b250) (offline backup source due to SSL certificate issues on the official website)
- **7-Zip or WinRAR**: For extracting mod archives

**Discord Channel Access:**
Some mods and support require access to the [VCNE Community Discord server](https://discord.com/channels/1336292943711047710). You must be logged into Discord and have joined the server to view download links and mod topics. Discord links in this guide will not work unless you are a member of the server and logged in.

**Important Notes:**
- **Always backup your game files** before installing any mod
- Follow the installation order exactly as presented for optimal compatibility
- Do not skip any steps in the core installation sequence (mods 0-10)

## Installation Order

**CRITICAL**: Follow the numbered sequence exactly as presented. The installation order ensures proper compatibility between all mods.

### 0. Base Game Installation
Install the base GTA Vice City Next Gen Edition from the repack:
1. Run `vcNE_setup.exe` from the `0 - GTAVCNE.EN.RU.Repack` folder
2. Complete the base installation to your desired game directory
3. **Do not launch the game yet** - proceed with mod installation first

### 1. VCNG Modern 1.1 (Zolika) - **CRITICAL FIRST STEP**
**Source**: [YouTube Tutorial](https://www.youtube.com/watch?v=ZTn4gd_3R7Q) | [Download](https://sharemods.com/ng2bo6fefjly/VCNG_Modern_1.1___40_Zolika__41_.zip.html)

This mod upgrades the game to version 1.0.8.0 and replaces ENB with ZolikaPatch for better stability and compatibility.

**Installation**:
1. **IMPORTANT**: Start with a clean VCNG installation
2. Copy `Vice City Next Gen Cleanup.bat` from `1 - Cleanup Batch` to your **game root directory**, then run it as a **normal user** (do NOT run as administrator - this will cause file detection issues) and let it finish
3. Copy all contents from `2 - New Files` to your **game root directory**, replace when prompted
4. **Optional**: For potential performance boost, copy DXVK 2.5.3 GPLAsync files from `3 - Redist`
5. Install any desired options from `4 - Optionals`

**What this includes**:
- Ultimate ASI Loader v7.8.0
- XLivelessAddon
- ZolikaPatch (replaces FusionFix for better compatibility)
- DXVK 2.5.3 GPLAsync (optional)
- Faithful timecycle without ENB

**IMPORTANT**: This mod uses ZolikaPatch, which is required for the Community Script Changes mod (#10) to work properly. Do NOT install FusionFix as it conflicts with ZolikaPatch.

### 2. VCNE Patch v1.2
**Source**: [Liberty City](https://libertycity.net/files/gta-4/220511-vcne-patch-v1-2.html)

**Installation**:
1. Copy all contents from `vcNE Patch v1.2` folder to your **game root directory**
2. Confirm file replacement when prompted
3. **IMPORTANT**: Do NOT install the FusionFix from the separate folder as it conflicts with ZolikaPatch from VCNG Modern

### 3. RX Side Mission Fixes V2 (VCNE 1.2)
**Source**: [VCNE Discord](https://discord.com/channels/1336292943711047710/1352691931859128510)

**Installation**:
1. Copy all contents from `common/` folder to `[Game Root Directory]/common/` (this includes carcols.dat, handling.dat, and script.img)
2. Copy all contents from `pc/` folder to `[Game Root Directory]/pc/` (this includes pre-built .img files for various map areas)
3. Confirm file replacement when prompted

### 4. Bribes & Sticky Wanted Zone (FIX 1)
**Source**: [VCNE Discord](https://discord.com/channels/1336292943711047710/1365403660590256179)

**Installation**:
1. Copy all contents from `_INSTALL/common/` to `[Game Root Directory]/common/`
2. Copy `_INSTALL/vc_generic.ide` to `[Game Root Directory]/pc/data/maps/vc_generic/`
3. Use OpenIV to import files from `_INSTALL/_model/` (bribestar.odr, bribestar.otd) into `[Game Root Directory]/pc/data/maps/vc_generic/vc_generic.img`
4. Use OpenIV to import files from `_INSTALL/_animation/` (pink_tablet.oad) into `[Game Root Directory]/pc/data/maps/vc_generic/vc_generic.img`
5. **IMPORTANT**: The required `bribestar.wdr` file is not included in the original mod archive. You must download it from the comment on the mod topic in the VCNE Discord: [Download from Discord comment](https://discord.com/channels/1336292943711047710/1365403660590256179/1366742706910400513). Once downloaded, copy this file to `[Game Root Directory]/pc/data/maps/vc_generic/vc_generic.img` using OpenIV. This version contains optimized lighting shaders for better compatibility with VCNG's rendering pipeline.

### 5. Vice City Nextgen Edition - Better Classic Fonts
**Source**: [NexusMods](https://www.nexusmods.com/gta4/mods/668)

**Installation**:
1. Choose language folder (`ENG` or `RUS`)
2. Copy all contents from your chosen language folder to your **game root directory**
3. Replace files when prompted

### 6. VCNGE - Mission Passed-Failed Restored
**Source**: [NexusMods](https://www.nexusmods.com/gta4/mods/669)

**Installation**:
1. Use OpenIV to import texture files (missionpassed.png, missionfailed.png, youhavewon.png) from `pc/textures/hud.wtd/` into `[Game Root Directory]/pc/textures/hud.wtd`
2. Use OpenIV to import SCO files from `common/data/cdimages/script.img/` into `[Game Root Directory]/common/data/cdimages/script.img`

### 7. Vice City Nextgen Edition - Busted-Wasted Fix
**Source**: [NexusMods](https://www.nexusmods.com/gta4/mods/670)

**Installation**:
1. Use OpenIV to import texture files (busted.png, wasted.png) from `pc/textures/hud.wtd/` into `[Game Root Directory]/pc/textures/hud.wtd`
2. Use OpenIV to import SCO file (main.sco) from `common/data/cdimages/script.img/` into `[Game Root Directory]/common/data/cdimages/script.img`

### 8. Adrenaline Pill System
**Source**: [GTAForums v1.1](https://gtaforums.com/topic/1002763-gta-vcng-restore-adrenaline-pickup-v11/) | **Fallback**: [Liberty City (Stable v1.0)](https://libertycity.net/files/gta-4/225352-adrenaline-pill-system-vice-city-next.html)

This mod restores the adrenaline pill system with 16 carefully placed pickups throughout Vice City. The newer v1.1 features enhanced gameplay mechanics including time-slowing effects during pickup, 30-second respawn timer, custom object animations, and promises future updates with health draining while sprinting and enemies flying back when killed under adrenaline effects.

**Installation**:
1. Copy `vc_generic.ide` to `[Game Root Directory]/pc/data/maps/vc_generic/`
2. Use OpenIV to import `adrenaline.wdr`, `adrenaline.wtd`, and `pickup_disc.wad` into `[Game Root Directory]/pc/data/maps/vc_generic/vc_generic.img`
3. Use OpenIV to import SCO files (`Adrenaline.sco`, `loader_script.sco`) into `[Game Root Directory]/common/data/cdimages/script.img`

**Compatibility Note**: If the newer v1.1 version causes startup crashes, use the fallback v1.0 version from Liberty City which has proven stability with this modpack configuration.

### 9. VCNE WeaponPatch v1.5 + Rhino
**Source**: [GTAForums](https://gtaforums.com/topic/1000467-gta-vice-city-next-gen-edition-weapon-patch-15-rhinopatch/)

This mod restores missing weapons from the original Vice City (Katana, Tec-9, Machete, Minigun, etc.).

**Installation**:
1. Copy all contents from `Game Dir` folder to your **game root directory**
2. Use OpenIV to drag SCO files from `Drag it to scripts.img` into `[Game Root Directory]/common/data/cdimages/scripts.img`
3. Use OpenIV to drag `apc.wft` & `apc.wtd` from `Drag it to vehicles.img` into `[Game Root Directory]/pc/models/cdimages/vehicles.img`
4. **Optional**: Install desired options from `Optional` folder

### 10. Community Script Changes Compatibility v6.0 - **FINAL SCRIPT STEP**
**Source**: [VCNE Discord](https://discord.com/channels/1336292943711047710/1392891871289675938)

This mod combines and fixes all the script-based mods installed previously.

**What it includes**:
- RX Side Mission Fixes by @rebusx
- Bribes FIX1 by @rebusx
- Mission Passed/Failed by @CyanFire
- Busted/Wasted by @CyanFire
- Adrenaline Pills Fix
- Weapon Lag Fix
- WeaponPatch v1.5 + Helipatch v1.1
- Panzer Cheat Fix + Additional Cheats

**Installation (With ZolikaPatch - RECOMMENDED)**:
1. Open OpenIV and navigate to your **game root directory's** `update` folder (create it if it does not exist)
2. Use File > Save As and set file type to "GTA IMG Archive (*.img)" to create a new IMG file named `SCMFixes.img` directly in the `update` folder
3. Open the newly created `SCMFixes.img` file in OpenIV and drag and drop all SCO files from the `SCO Files` folder into it
4. Copy and replace `american.gxt` file to `[Game Root Directory]/update/common/text`
5. Copy and replace `cuts.IMG` file to `[Game Root Directory]/update/pc/anim`

## Optional Enhancements

The following mods are optional and can be installed to enhance your experience. These can be installed in any order after completing the core installation (mods 0-10).

### 11. GTA VC NextGen HD CarPack (Lore Friendly by Myst7) (Optional)
**Source**: [NexusMods](https://www.nexusmods.com/gta4/mods/530)

This mod replaces vehicle models with high-definition versions while maintaining the original Vice City aesthetic.

**Installation**:
1. Copy `common/data/handling.dat` to `[Game Root Directory]/common/data/`
2. Copy `common/data/vehicles.ide` to `[Game Root Directory]/common/data/`
3. Copy `common/data/carcols.dat` to `[Game Root Directory]/common/data/`
4. Copy `common/text/american.gxt` to `[Game Root Directory]/common/text/`
5. Use OpenIV to import `pc/models/cdimages/vehicles.img` contents into `[Game Root Directory]/pc/models/cdimages/vehicles.img`

### 12. The Nextgen Edition - Better Handling (Optional)
**Source**: [NexusMods](https://www.nexusmods.com/grandtheftautovicecity/mods/631)

Improves vehicle handling characteristics for a more refined driving experience.

**Installation**: 
1. **Always make a backup first!**
2. Copy `handling.dat` from `GTA VC NGE Better Handling` folder to `[Game Root Directory]/common/data/`

### 13. Oceanview (Optional)
**Source**: [NexusMods](https://www.nexusmods.com/gta4/mods/585)

Enhances interior locations with improved textures and models.

**Installation**:
1. Use OpenIV to import contents from `pc/data/maps/vc_int/hotel.img` into `[Game Root Directory]/pc/data/maps/vc_int/vc_hotel.img`
2. Use OpenIV to import contents from `pc/data/maps/vc_night/neon_beach.img` into `[Game Root Directory]/pc/data/maps/vc_night/neon_beach.img`
3. Use OpenIV to import contents from `pc/data/maps/vc_oceandrv/vc_oceandrv.img` into `[Game Root Directory]/pc/data/maps/vc_oceandrv/vc_oceandrv.img`

**Important**: Note the naming discrepancy - the mod's `hotel.img` file needs to be imported into the game's `vc_hotel.img` file.

### 14. GTA VCNG - Custom_Exe & OpenIV_Fix (Optional)
**Source**: [VCNE Discord](https://discord.com/channels/1336292943711047710/1391393855668228097)

Provides alternative executables and OpenIV compatibility improvements.

**Installation**:
1. Copy `GTA VCNG.exe` to your **game root directory**
2. Copy `gtaEncoder.exe` to your **game root directory**
3. Copy `GTAIV.exe` to your **game root directory**
4. Create a desktop shortcut from `GTA VCNG.exe` for convenient game access

## Important Notes

1. **Installation Order is Critical**: Follow the numbered sequence exactly for mods 0-10 to ensure proper compatibility
2. **Optional Mods Flexibility**: Mods 11-14 are optional enhancements that can be installed in any order after completing the core installation (0-10)
3. **Complete Installation Required**: Install all components of each mod (including SCO files) as described in their installation steps - the Community Script Changes mod will integrate and fix any conflicts
4. **Backup Policy**: Always backup your game files before installing any mod to prevent data loss
5. **ZolikaPatch vs FusionFix**: Use ZolikaPatch (included in VCNG Modern) - do NOT install FusionFix as it conflicts with ZolikaPatch and breaks Community Script Changes compatibility
6. **Community Support**: Most mods come from VCNE Community Discord Server (ID: 1336292943711047710)
7. **Save Compatibility**: Some mods may affect save game compatibility - backup saves before installation

## Troubleshooting

**Common Issues and Solutions:**

- **SecuROM Errors**: Run the executables from the "Redistributables" folder included with the base game
- **Memory Issues**: Use `-availablevidmem 8000` command line parameter (or adjust based on your VRAM amount)
- **Game Crashes**: Verify you followed the installation order correctly and all mod components are properly installed
- **Missing Textures**: Ensure all .wtd and .img files were properly imported using OpenIV
- **Script Errors**: Verify Community Script Changes Compatibility mod was installed last and all SCO files are in the correct locations
- **Performance Issues**: Adjust command line parameters and consider disabling optional DXVK if experiencing compatibility problems

## Performance Optimization

### Command Line Parameters

Create a `commandline.txt` file in your **game root directory** with the following recommended parameters:

```
-width 1920
-height 1080
-refreshrate 60
-frameLimit 60
-novblank
-availablevidmem 8000
-nomemrestrict
-noprecache
-norestrictions
```

**Parameter Explanations**:
- `-width 1920`: Sets display width (adjust for your resolution - use 2560 for ultrawide 1080p)
- `-height 1080`: Sets display height (adjust for your resolution)
- `-refreshrate 60`: Sets refresh rate to 60Hz (adjust to match your monitor's refresh rate)
- `-frameLimit 60`: Limits FPS to 60 (adjust as needed for your monitor's refresh rate)
- `-novblank`: Disables VSync for potentially better performance (can cause screen tearing)
- `-availablevidmem 8000`: Sets available VRAM in MB (adjust based on your graphics card - use 4000 for 4GB, 8000 for 8GB+, etc.)
- `-nomemrestrict`: Removes memory restrictions for improved performance on modern systems
- `-noprecache`: Disables texture precaching to reduce loading times and memory usage
- `-norestrictions`: Removes various game restrictions for better modding compatibility

**For Ultrawide Users**: Replace width/height with `-width 2560 -height 1080` for 21:9 ultrawide monitors.

## Credits

**VCNE Community Discord**: For most mods and ongoing support
**nextgen.limited**: For the base game
**@xdd5110** & **teamdaka**: Community Script Changes Compatibility
**@rebusx**: RX Side Mission Fixes and Bribes Fix
**@CyanFire**: Mission Passed/Failed and Busted/Wasted fixes
**Zolika**: VCNG Modern package
**Revolution Team**: GTA Vice City Next Gen Edition
