---
sidebar_position: 9.5
description: "Read a microSD card on Zephyr: the SD stack Zephyr already has, the four things you write, a file browser on the LCD, one CMakeLists.txt per module, and a USB card reader bonus."
---

# SD Card

The EFZ-ESP32S3 has a microSD slot. A card is where a product keeps its logs, its settings and its data, and on Zephyr almost all the hard work to use one is already done for you. In this lesson you find out exactly what Zephyr gives you, write the small part that is yours, and build a file browser on the LCD.

Along the way the app gets a cleaner build: each module brings its own `CMakeLists.txt` and `Kconfig`, and the app pulls it in with one line, the same way Zephyr organizes its drivers. At the end, a bonus turns the board into a USB card reader for your computer.

Watch the video for this lesson: [Zephyr RTOS with EmbeddedFun | #9 SD Card on Zephyr and a Modular CMake Build](https://youtu.be/LKUFTumLBt4).

<LessonMeta time="about 45 minutes" need="the EFZ, its LCD, a microSD card and a USB cable" before="Writing Drivers" beforeHref="/docs/zephyr-training/intermediate/writing-drivers" />

<br/>

---

## The SD card stack in Zephyr

An SD card in Zephyr is a stack of layers. You only write the top one:

![The SD card stack in Zephyr, top to bottom: your code, file system API, FatFs, disk access, SD card disk driver, SD stack, SD host driver; only your code is lit, everything below is part of Zephyr](/img/sd-card/01-sd-stack.jpg)

*Seven layers, and only the top one is ours. Everything below is part of Zephyr.*

| Layer | What it does | Where it lives |
|---|---|---|
| **your code** | `fs_mount()`, `fs_opendir()`, `fs_readdir()` | `app/src/modules/sd/sd.c` |
| file system API | one API for every file system | `zephyr/include/zephyr/fs/fs.h` |
| FatFs | the FAT / exFAT library | `modules/fs/fatfs` (`ff.h`) + `zephyr/subsys/fs/fat_fs.c` |
| disk access | disks by name, for example `"SD"` | `zephyr/include/zephyr/storage/disk_access.h` |
| SD card disk driver | turns the card into a disk (`zephyr,sdmmc-disk`) | `zephyr/drivers/disk/sdmmc_subsys.c` |
| SD stack | wakes the card up, reads its size | `zephyr/subsys/sd` |
| SD host driver | talks to the ESP32-S3's SD controller | `zephyr/drivers/sdhc/sdhc_esp32.c` |

It starts in the board file. The slot is wired with four data lines at 25 MHz, and inside it sits a disk node named `SD`:

```dts title="efz-handson/boards/embeddedfun/efz_esp32s3/efz_esp32s3_procpu.dts (excerpt)"
&sdhc {
    sdhc0: sdhc@0 {
        status = "okay";
        pinctrl-0 = <&sdhc0_default>;
        pinctrl-names = "default";
        bus-width = <4>;
        max-bus-freq = <25000000>;

        mmc {
            compatible = "zephyr,sdmmc-disk";
            disk-name = "SD";
            status = "okay";
        };
    };
};
```

![The board file open in VS Code with the &sdhc node highlighted: bus-width 4, 25 MHz, and the mmc child with compatible zephyr,sdmmc-disk and disk-name SD](/img/sd-card/02-board-node.jpg)

*The board file wires the slot with four data lines at 25 MHz and names the disk SD.*

**How the node becomes a disk.** The disk driver inside Zephyr has the same compatible, and when it starts it registers a disk under the node's `disk-name`:

```c title="zephyr/drivers/disk/sdmmc_subsys.c (excerpt)"
#define DT_DRV_COMPAT zephyr_sdmmc_disk
...
return disk_access_register(&data->disk_info);
```

**Why the path is `/SD:`.** FatFs finds the disk by the same name. Zephyr builds FatFs's list of volume names from the devicetree, so every SD card node adds its `disk-name` there:

```c title="zephyr/modules/fatfs/zephyr_fatfs_config.h (excerpt)"
#define _FF_DISK_NAME(node) DT_PROP(node, disk_name),
...
DT_FOREACH_STATUS_OKAY(zephyr_sdmmc_disk, _FF_DISK_NAME)
```

![zephyr_fatfs_config.h in VS Code: FF_VOLUME_STRS is built with DT_FOREACH_STATUS_OKAY over every disk node, using each node's disk_name](/img/sd-card/03-disk-name.jpg)

*FatFs builds its volume names from the devicetree, so the disk name becomes the path.*

In your code, the path `/SD:` means "the disk called SD". Rename the disk in the devicetree and the path changes with it.

<br/>

---

## The recipe, from Zephyr's own sample

Zephyr's file system sample, `zephyr/samples/subsys/fs/fs_sample`, does exactly this. Its config has three lines that matter:

```ini title="zephyr/samples/subsys/fs/fs_sample/prj.conf (excerpt)"
CONFIG_DISK_ACCESS=y
CONFIG_FILE_SYSTEM=y
CONFIG_FAT_FILESYSTEM_ELM=y
```

The SD card driver isn't in the list. `CONFIG_DISK_DRIVER_SDMMC` turns itself on because the devicetree has a `zephyr,sdmmc-disk` node.

The key code is a FAT work area and a mount struct. `FATFS` comes from the FAT library's header `ff.h`; `struct fs_mount_t` comes from Zephyr's `zephyr/fs/fs.h`:

```c title="zephyr/samples/subsys/fs/fs_sample/src/main.c (excerpt)"
static FATFS fat_fs;
/* mounting info */
static struct fs_mount_t mp = {
    .type = FS_FATFS,
    .fs_data = &fat_fs,
};
```

![Zephyr's fs_sample main.c with the KEY PART badge 'the mount struct': static FATFS fat_fs and struct fs_mount_t mp with .type FS_FATFS and .fs_data &fat_fs](/img/sd-card/04-mount-struct.jpg)

*The sample's FAT work area and mount struct. Our module uses the same pair.*

You fill three fields of `struct fs_mount_t`: `type`, `mnt_point` and `fs_data`. Zephyr fills in the rest when the card is mounted. Then `fs_mount(&mp)` puts the card at its mount point, and listing a folder is open, read until the name comes back empty, close:

```c title="zephyr/samples/subsys/fs/fs_sample/src/main.c (excerpt, lsdir)"
for (;;) {
    /* Verify fs_readdir() */
    res = fs_readdir(&dirp, &entry);

    /* entry.name[0] == 0 means end-of-dir */
    if (res || entry.name[0] == 0) {
        break;
    }
    ...
```

![fs_sample's lsdir loop with the KEY PART badge 'fs_mount + the listing loop': fs_readdir until entry.name[0] is 0](/img/sd-card/05-listing-loop.jpg)

*Read entries until the name comes back empty.*

**What an SD card needs in Zephyr:**

1. A devicetree node: `compatible = "zephyr,sdmmc-disk"; disk-name = "SD";` (the disk driver turns on by itself)
2. Three config options: `CONFIG_DISK_ACCESS`, `CONFIG_FILE_SYSTEM`, `CONFIG_FAT_FILESYSTEM_ELM`
3. A FAT work area and a mount struct: `static FATFS fat;` + `struct fs_mount_t { FS_FATFS, &fat, "/SD:" }`
4. `fs_mount()`, then `fs_opendir()` / `fs_readdir()` / `fs_closedir()` like any folder

![Recap card: what an SD card needs in Zephyr, a devicetree node, three config options, a FAT work area and a mount struct, then fs_mount and the open, read, close calls](/img/sd-card/06-recap-sd.jpg)

*The whole recipe: a node, three config options, one struct, `fs_mount()`.*


<br/>

---

## Our module: a file browser on the LCD

The code is in [efz-handson](https://github.com/huunghiaspkt/efz-handson) (`git pull` in `efz-handson-ws/efz-handson` if your workspace is older than this page). The browser is a new module next to `env` and `io`:

```text
app/src/modules/sd/
├── CMakeLists.txt   # its build file
├── Kconfig          # its switch
├── sd.c             # mount, list, keys
├── sd.h
├── sd_page.c        # LCD page
└── sd_usb.c         # bonus: USB reader
```

### Kconfig: what the module turns on

The module's switch selects the same things as the sample: disk access, the SD card driver, the file system and FAT:

```kconfig title="app/src/modules/sd/Kconfig (excerpt)"
config APP_MODULE_SD
    bool "microSD card browser"
    default y
    select INPUT
    select DISK_ACCESS
    select DISK_DRIVER_SDMMC
    select FILE_SYSTEM
    select FAT_FILESYSTEM_ELM
```

In `prj.conf` the app also turns on exFAT, because big cards usually come formatted that way:

```ini title="app/prj.conf (excerpt)"
# microSD: FAT and exFAT
CONFIG_FS_FATFS_EXFAT=y
```

### Mount the card

The same pair as in the sample, plus the mount point:

```c title="app/src/modules/sd/sd.c (excerpt)"
#define MOUNT_POINT    "/SD:"

static FATFS fat;
static struct fs_mount_t mnt = {
    .type = FS_FATFS,
    .fs_data = &fat,
    .mnt_point = MOUNT_POINT,
};
```

Mounting is one call. With no card, `fs_mount()` fails and the LCD says so. With a card, the title shows its format:

```c title="app/src/modules/sd/sd.c (excerpt)"
static int mount_card(void)
{
    int err = fs_mount(&mnt);

    if (err) {
        LOG_WRN("no card (%d)", err);
        show_message("microSD", NO_CARD);
        return err;
    }
    mounted = true;
    strcpy(path, MOUNT_POINT);

    snprintk(format, sizeof(format), "/  %s",
         fat.fs_type == FS_EXFAT ? "exFAT" : fat.fs_type == FS_FAT32 ? "FAT32" :
         fat.fs_type == FS_FAT16 ? "FAT16" : "FAT12");
    LOG_INF("card mounted, %s", &format[3]);
    return list_folder();
}
```

`list_folder()` is the sample's loop: open, read until the name is empty, close. Folders get a `/` at the end of their name, and below the top folder the first entry is `..` so you can go back up. The list goes to the LCD as a message on a zbus channel, like the sensor readings in [Sensors](./i2c-sensors.md), and `sd_page.c` adds a third LCD page, "microSD".

### Two buttons, single and double press

The double-press logic isn't ours either. Zephyr's `zephyr,input-double-tap` filter does it, set up in the board overlay: a single press on BN1 means down, on BN2 up, and a double press within 500 ms means enter.

```dts title="app/boards/efz_esp32s3_procpu.overlay (excerpt)"
#include <zephyr/dt-bindings/input/input-event-codes.h>

/* BN1/BN2 single and double press for the microSD browser. */
/ {
    double_tap {
        compatible = "zephyr,input-double-tap";
        input-codes = <INPUT_KEY_0>, <INPUT_KEY_1>;        /* BN1, BN2 */
        single-tap-codes = <INPUT_KEY_DOWN>, <INPUT_KEY_UP>;    /* next, previous */
        double-tap-codes = <INPUT_KEY_ENTER>, <INPUT_KEY_ENTER>;    /* open */
        double-tap-delay-ms = <500>;
    };
};
```

The same overlay keeps the `&sht30` line from [Writing Drivers](./writing-drivers.md), so the app still reads the sensor through our own driver.

The input callback only turns each key into a message in a queue. All the card work happens in one thread, so two things never use the card at the same time. Opening a folder adds its name to the path and lists it again; `..` cuts the last part off; opening a file does nothing, because this browser only lists files.

### Card detect

The thread waits for a key for half a second at most. When no key comes, it checks the card: the slot has a card-detect pin, and `disk_access_status("SD")` tells whether a card is there. Pull the card out and the module unmounts it; when a card goes back in, it mounts again. On Rev 1 boards, put the card back with the board unplugged.

```c title="app/src/modules/sd/sd.c (excerpt, sd_thread)"
while (true) {
    if (k_msgq_get(&key_q, &key, K_MSEC(500)) != 0) {
        check_card();
    } else if (key == KEY_READER) {
    ...
```

and `check_card()` asks the disk driver:

```c title="app/src/modules/sd/sd.c (excerpt, check_card)"
bool present = disk_access_status("SD") != DISK_STATUS_NOMEDIA;
```

<br/>

---

## One folder, one module

Until now, every module listed its files in the app's `CMakeLists.txt`, one by one, behind its switch. That works for two modules, but each new module makes the file the whole app depends on longer:

```cmake title="app/CMakeLists.txt (excerpt)"
# Modules
target_sources_ifdef(CONFIG_APP_MODULE_ENV app PRIVATE
  src/modules/env/env.c
  src/modules/env/env_page.c
)
```

Zephyr's own `drivers/CMakeLists.txt` has no file names at all. Each line says: if this switch is on, go into that folder. The disk driver and the SD host driver you just used come in this way:

```cmake title="zephyr/drivers/CMakeLists.txt (excerpt)"
add_subdirectory_ifdef(CONFIG_DISK_DRIVERS disk)
...
add_subdirectory_ifdef(CONFIG_SDHC sdhc)
```

![Zephyr's drivers/CMakeLists.txt with the KEY PART badge add_subdirectory_ifdef: one line per driver folder, behind its Kconfig switch](/img/sd-card/07-zephyr-drivers-cmake.jpg)

*Zephyr's drivers/CMakeLists.txt names folders, not files: if the switch is on, go into that folder.*

The SD module does the same. One line in the app's `CMakeLists.txt` for its folder:

```cmake title="app/CMakeLists.txt (excerpt)"
add_subdirectory_ifdef(CONFIG_APP_MODULE_SD src/modules/sd)
```

and one in `app/Kconfig` for its switch:

```kconfig title="app/Kconfig (excerpt)"
rsource "src/modules/sd/Kconfig"
```

And the module's own build file adds its files to the same `app` target, so the names stay short. The USB file has its own switch:

```cmake title="app/src/modules/sd/CMakeLists.txt"
# SPDX-License-Identifier: Apache-2.0

target_sources(app PRIVATE
  sd.c
  sd_page.c
)
target_sources_ifdef(CONFIG_APP_SD_READER app PRIVATE sd_usb.c)
```

![The SD module's own CMakeLists.txt with the KEY PART badge 'the module's CMakeLists': target_sources(app PRIVATE sd.c sd_page.c) and sd_usb.c behind CONFIG_APP_SD_READER](/img/sd-card/08-module-cmakelists.jpg)

*The module lists its own files and keeps the USB file behind its own switch.*

Everything about the module now lives in its folder: code, switch and build. To add a module, add a folder and two lines. To remove one, turn its switch off: `prj.conf` already has the line `# CONFIG_APP_MODULE_SD=n`, so just remove the `#`.

![Recap card: one folder, one module. The app's CMakeLists.txt names the folder with add_subdirectory_ifdef, the folder's CMakeLists.txt lists its own files, and app/Kconfig pulls in the folder's switch with rsource](/img/sd-card/09-recap-cmake.jpg)

*The app names the folder; the folder brings its build file and its switch.*

<br/>

---

## Build, flash and browse

<BoardTabs>
<BoardTab value="esp32s3_devkitc" unsupported="the DevKitC has no microSD slot or LCD, and the EFZ hands-on workspace (app, LCD, board files) is built for the EFZ-ESP32S3." />
<BoardTab value="efz_esp32s3">

From `efz-handson-ws`, with the card already in the slot:

```bash
west build -p -b efz_esp32s3/esp32s3/procpu efz-handson/app
west flash
west espressif monitor
```

The build output shows CMake going into `src/modules/sd` and compiling `sd.c` and `sd_page.c`. On the monitor:

```text
<inf> card: card mounted, exFAT
<inf> card: /SD: (7 entries)
```

On the board, press **BOOT** until the LCD shows the **microSD** page, then:

- **BN1**: move down, **BN2**: move up
- **double press**: open the selected folder, and `..` takes you back up
- pull the card out: the LCD says "No card." and the monitor prints `card removed`

</BoardTab>
</BoardTabs>

:::info
A card used on a Mac also holds hidden folders such as `.Spotlight-V100`, `.fseventsd` and `.Trashes`. The browser lists them like any other folder.
:::

<br/>

---

## Bonus: the board as a USB card reader

The card reader needs USB, and USB moves the console too, so it isn't in the default build. It's a **snippet**: a small folder with an overlay and a config file that you add with `-S`. It's the same idea as the module: everything for one feature lives in one folder. (Snippets came in Zephyr 3.4; see the [snippets documentation](https://docs.zephyrproject.org/latest/build/snippets/index.html).)

```text
app/snippets/sd-usb/
├── snippet.yml      # name, files
├── sd-usb.overlay   # console on USB
└── sd-usb.conf      # USB stack, MSC
```

`snippet.yml` gives the snippet its name and lists what it adds to the build:

```yaml title="app/snippets/sd-usb/snippet.yml"
# USB console and card reader: west build ... -S sd-usb
name: sd-usb
append:
  EXTRA_DTC_OVERLAY_FILE: sd-usb.overlay
  EXTRA_CONF_FILE: sd-usb.conf
```

The app's `CMakeLists.txt` adds `list(APPEND SNIPPET_ROOT ${CMAKE_CURRENT_LIST_DIR})` so the build finds snippets in `app/snippets/`.

**The drive.** `sd_usb.c` makes a USB mass-storage drive from a disk named `SDR`, a thin wrapper around the `SD` disk. While the board is using the card it tells the computer there is no card in the drive, and it blinks LED1 on every read and LED2 on every write:

```c title="app/src/modules/sd/sd_usb.c (excerpt)"
USBD_DEFINE_MSC_LUN(sd, "SDR", "EFZ", "microSD", "1.00");
```

**Only one side owns the card.** If the board and the computer both wrote to it, the file system would break. Holding BN1 unmounts the card on the board and hands it to the computer. To take it back, eject it on the computer, then hold BN1 again.

<BoardTabs>
<BoardTab value="esp32s3_devkitc" unsupported="the DevKitC has no microSD slot." />
<BoardTab value="efz_esp32s3">

```bash
west build -p -b efz_esp32s3/esp32s3/procpu efz-handson/app -S sd-usb
```

This build moves the console off the port you usually flash through, so the board can't be reset into download mode from the computer:

1. Hold **BOOT**, tap **RESET**, let go of BOOT (download mode).
2. Flash, naming the board's port (for example `/dev/cu.usbmodem2101` on macOS, `/dev/ttyACM0` on Linux, `COM5` on Windows):

   ```bash
   west flash --esp-device <your-port>
   ```

3. Tap **RESET** once more to run the app.

Then hold **BN1** for a second: the LCD shows "Card reader" and the card appears on your computer. Copy a file to it and LED2 blinks while it writes. Eject it on the computer, hold BN1 again, and the new file is in the board's list.

</BoardTab>
</BoardTabs>

:::tip[Speed and format]
The ESP32-S3's USB port is Full Speed, so expect about 1 MB/s (measured: 0.78 MB/s write, 0.97 MB/s read). That's fine for a few files, not for a movie. Use exFAT on a big card: the Mac mounted our exFAT card in about a second, while a 64 GB card in FAT32 took more than ten.
:::

The yellow `usbd_msc` lines in the console at each hand-over are USB cleanup and are harmless.

<br/>

---

## Your turn

The `env` and `io` modules still list their files in `app/CMakeLists.txt`. Give each one its own `CMakeLists.txt`, replace their `target_sources_ifdef` blocks with `add_subdirectory_ifdef`, and build again with `-p`. Then set `CONFIG_APP_MODULE_ENV=n` in `prj.conf` and check that `env.c` is no longer built.
