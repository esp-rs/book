# Application Startup and Bootloader

Upon power up, many embedded devices will just start executing code from an address in flash memory. Espressif chips are a bit more complicated, and require some steps to setup flash memory, a cache and some other miscellaneous operations. For this, we require a bootloader which is a simple application that sets up the aforementioned operations, then jumps to executing other code.

To boot an application, Espressif devices use 2 bootloaders:

- First Stage Bootloader (ROM Bootloader): Sets up architecture-specific registers, checks the [boot mode][boot-mode] and reset reason, and loads the second stage bootloader. This bootloader is burned into ROM, and exists as part of SoC and therefore doesn't need to be flashed, nor can it be changed.
- Second Stage Bootloader: Loads your application and sets up the memory (RAM, PSRAM or flash).

The second stage bootloader whilst not _technically_ required (see [Direct Boot](#direct-boot)), is advised as it allows OTA support (the first stage bootloader only loads applications from a fixed offset in flash) and also enables flash encryption and secure boot. For more information, see the [OTA section](./ota.md).

For more information about the startup process, please check [ESP-IDF documentation][esp-idf-startup]. However, note that some aspects may be ESP-IDF specific.

[boot-mode]: https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/boot-mode-selection.html?highlight=boot%20mode
[esp-idf-startup]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-guides/startup.html

## Second Stage Bootloader

At the moment, only ESP-IDF Bootloader is supported as a second stage bootloader, this will change in the future as we plan to add support for other bootloaders, such as [MCUBOOT]. Alternatively, you can boot your application [without a second stage bootloader](#direct-boot).

### ESP-IDF Bootloader

Uses the [ESP image format][esp-image-format], see more information in [ESP-IDF documentation][esp-idf-second-stage-bootloader]. The ESP-IDF bootloader is used with a partition table to know where to place the binary.

[esp-idf-second-stage-bootloader]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-guides/startup.html#second-stage-bootloader

#### Partition Tables

Flash memory of the Espressif devices can store multiple applications along with various types of data, such as calibration data, filesystems, and parameter storage. To manage this, a partition table is flashed at the default offset device.

The ESP-IDF second stage bootloader will know where to place the binary by looking at the partition table. Each entry in the partition table has a name (label), type (`app`, `data`, or something else), subtype and the offset in flash where the partition is loaded.

When working with [`espflash`][espflash], if you don't provide a second stage bootloader or partition table, `espflash` will use a default bootloader and partition table, but you can also create a [custom partition table][custom-partition-table].


[esp-image-format]: https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/firmware-image-format.html
[espflash]: ../getting-started/tooling/espflash.md
[custom-partition-table]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-guides/partition-tables.html#creating-custom-tables

#### Building a Custom ESP-IDF Bootloader

The `espflash` and `cargo-espflash` include pre-built ESP-IDF [bootloaders] that are compiled using the default settings, making it easy to get started without additional configuration. However, if you require more advanced functionality or custom settings, you will need to build the bootloader yourself to tailor it to your specific needs.

To build a custom ESP-IDF bootloader:
1. [Install ESP-IDF][esp-idf-install].
2. Create a new project or go to an already existing one.
   - Using any examples under the `esp-idf/examples` directory is the easiest way.
3. Make desired bootloader changes using `idf.py menuconfig` or editing the `sdkconfig` file.
   - See [Configuration Options Reference][config-reference] for more information.
4. Build the bootloader with `idf.py set-target <CHIP_TARGET> build bootloader`.
   - The resulting bootloader binary will be placed under `build/bootloader/bootloader.bin`.
5. Use the built bootloader binary in `espflash/cargo-espflash` with the `--bootloader` flag or with the [configuration file][espflash-config-file].


[bootloaders]: https://github.com/esp-rs/espflash/tree/main/espflash/resources/bootloaders
[esp-idf-install]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html#installation
[config-reference]: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/kconfig-reference.html#configuration-options-reference
[espflash-config-file]: https://github.com/esp-rs/espflash/tree/main/espflash#configuration-files
[MCUBOOT]: https://docs.mcuboot.com/

## Direct Boot

The [`esp-bootloader-direct-boot`] crate lets the first stage bootloader start your application directly, without a second stage bootloader, partition table or app image header. It is experimental and not recommended for any use other than testing.

Direct boot is not supported on ESP32 and ESP32-S2, and has no OTA, app descriptor or secure boot support. Also, `#[ram(reclaimed)]` is not available, as there is no second stage bootloader memory to reclaim. See the crate's README for flashing instructions and other caveats.

[`esp-bootloader-direct-boot`]: https://github.com/esp-rs/esp-hal/tree/main/esp-bootloader-direct-boot
