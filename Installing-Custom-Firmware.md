The first step is to take your Switch's native (system, default, comes with, etc) firmware to custom firmware.

Firmware is a type of software that controls device hardware. We will be installing custom firmware so we can access your Switch.

**If you are only modding Animal Crossing or Pokemon, do NOT install on emu! This opens you up to a ban risk for no reason. Never mod competitive games, Nintendo will ban you. You have been warned.**

For a video tutorial, please see [How to Install Custom Firmware on Switch For ACNH Pokemon Hacking (NO EMU) FULL SETUP! (2021)](https://www.youtube.com/watch?v=zwp5IrwgoSE&t=44s)

## Download CFW files
**Hekate**: This is known as the "bootloader", which means it's what we use to launch the Switch into custom firmware mode. Download the most recent zip folder here: [Hekate](https://github.com/CTCaer/Hekate/releases/)

**Hekate.ini**: Configuration file for Hekate. Download the file here: [Hekate ini](https://nh-server.github.io/switch-guide/files/sys/hekate_ipl.ini) 

**Bootlogos zip**: Download the zip folder here: [bootlogos](https://nh-server.github.io/switch-guide/files/bootlogos.zip)

**Atmosphere**: Atmosphere is the custom firmware we will be using. Download the most recent bin release here: [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere/releases)

**Lockpick RCM**: This is an encryption tool. Download the latest bin here: [Lockpick](https://github.com/shchmue/Lockpick_RCM/releases)

**JKSV**: JKSV is a file management system used to organize save files on your Switch. It allows you to have multiple saves on one device. Download the `jksv.nro` file here: [JKSV](https://github.com/J-D-K/JKSV/releases)

**FTPD**: FTP application that lets you transfer files between your Switch and PC. Download the latest `ftpd.nro` here: [FTPD](https://github.com/mtheall/ftpd/releases)

**NXThemesInstaller**: For your Switch's new home menu. Download the latest `NXThemesInstaller.nro` here: [NXThemes](https://github.com/exelix11/SwitchThemeInjector/releases)

**NXShell**: A file explorer for your Switch. Download latest `NX-Shell.nro` here: [NXShell](https://github.com/joel16/NX-Shell/releases)

**HB AppStore**: This is the customized menu that will replace your eShop. Download the `appstore.nro` here: [HB Appstore](https://github.com/fortheusers/hb-appstore/releases)

**Sys-botbase**: The files used to communicate between your Switch and PC modding tools like Poker, Mobile Spawner, and Orderbot. Download the most recent `sys-botbase.zip` here: [Sys-botbase](https://github.com/olliz0r/sys-botbase/releases)

**ldn**: The files used in conjunction with sys-botbase. Download the most recent `ldm_mitm.zip` here: [ldn_mitm](https://github.com/spacemeowx2/ldn_mitm/releases)

For a complete set of files, download and unzip this [folder](https://drive.google.com/file/d/1BOQj2JiRagG1pCpHN9EsuWc37AKGge5x/view?usp=sharing). Drag the contents into the SD card root.

## Preparing your SD card
1. Insert your SD card into your PC
2. Unzip the Atmosphere zip folder. Drag those contents into your SD card root
3. Copy the `bootloader` folder from the Hekate zip into your SD card root
4. Copy the `bootloader` folder from the bootlogos zip into your SD card root (Click "yes" or "ok" to merge bootloader folders, if asked)
5. Copy the `hekate_ipl.ini" file to the `bootloader` folder on your SD card
6. Copy the `LockPick_RCM.bin` to the `/bootloader/payloads` folder on your SD card
7. Create a folder named `appstore` inside your `/switch` folder on your SD card
8. Copy the `appstore.nro` file into the new `appstore` folder from step 7
9. Copy the `jksv.nro`, `ftpd.nro`, `NX-shell.nro`, and `NXThemesInstaller.nro` files into the `/switch` folder on your SD card
10. Copy the `sys-botbase` and `ldn_mitm` files into your SD card root
11. Re-insert your SD card back into your Switch