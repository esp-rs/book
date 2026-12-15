# Hardware Overview

The crates under the `esp-rs` organization include support for the [ESP32, ESP32-S, ESP32-C, ESP32-H and ESP32-P Series SoCs][espressif-socs]. See the [`esp-hal` README][esp-hal-supported-devices] for the full list of supported chips.

Each SoC has its own unique features while sharing some common traits. To select the appropriate chip for your project, please use the [Espressif Product Selector][product-selector].

The Espressif portfolio is based on two different system architectures:

- [Xtensa][xtensa-architecture]: The ESP32, ESP32-S2 and ESP32-S3 are based on the Xtensa architecture.
- [RISC-V][riscv-architecture]: The ESP32-C, ESP32-H and ESP32-P series, as well as the ESP32-S31, are based on the RISC-V architecture.

We won't go into the details or differences between the two architectures here. Rust's official support differs between the two architectures. The RISC-V targets are Tier 2 targets of the official Rust toolchain. The Xtensa targets are only Tier 3, because Rust uses LLVM as part of its compiler infrastructure, and Xtensa support in upstream LLVM is still experimental and incomplete. For this reason, we maintain custom forks of both LLVM and the Rust compiler that include Xtensa support, and we are actively working to upstream our changes to enable official support in the future.

> [!NOTE]
> We are actively working to upstream our forks. Below is the current status:
>
> 1. LLVM fork: The Xtensa backend, including ESP32-S3 support, is available in upstream LLVM as an experimental target, but the upstreaming is not complete yet. For details, refer to the [tracking issue][llvm-github-fork-upstream issue].
> 2. Rust compiler fork: The Xtensa targets are available upstream as [Tier 3][rust-tier-3] targets. Further progress depends on the remaining changes being upstreamed into LLVM.

Feel free to refer to the [Technical Documentation][espressif-docs] for more information about the different SoCs.

> [!NOTE]
> The ESP8266 is not supported by `esp-hal`.
>
> However, the ESP32-C2 (ESP8684) and ESP32-C3 (ESP8685) are supported. Notably, the ESP32-C3 is pin-compatible with the ESP8266, making it a suitable drop-in replacement.

[espressif-socs]: https://www.espressif.com/en/products/socs
[product-selector]: https://products.espressif.com/#/
[xtensa-architecture]: https://www.cadence.com/content/dam/cadence-www/global/en_US/documents/tools/silicon-solutions/compute-ip/isa-summary.pdf
[riscv-architecture]: https://en.wikipedia.org/wiki/RISC-V
[espressif-docs]: https://www.espressif.com/en/support/documents/technical-documents
[llvm-github-fork-upstream issue]: https://github.com/espressif/llvm-project/issues/4
[rust-tier-3]: https://doc.rust-lang.org/nightly/rustc/platform-support.html#tier-3
[esp-hal-supported-devices]: https://github.com/esp-rs/esp-hal/tree/main/esp-hal#supported-devices

## Understanding an Espressif DevKit

Let's take the [ESP32-C6-DevKitC-1][c6-devkitc] as an example. It's a development board based on ESP32-C6 which comes with:

![ESP32-C6-DevKitC-1](../assets/esp32-c6-devkitc-1-v1.2.png)

- ESP32-C6-WROOM-1 module:
  - Wi-Fi, BLE, and IEEE 802.15.4 support.
  - 8 MB SPI flash.
- GPIO pins available for use.
- 2 buttons: Boot and Reset
  - Boot button: Download button. Holding down Boot and then pressing Reset initiates Firmware Download mode for downloading firmware through the serial port.
    - For more information, see [Boot Mode Selection][boot-mode-selection].
  - Reset button: Resets the device.
- 2 USB-C ports:
  - USB-C to UART port: Used for power supply to the board, for flashing applications to the chip, as well as the communication with the ESP32-C6 chip via the on-board USB-to-UART bridge.
  - USB-C port: Used for power supply to the board, for flashing applications to the chip, for communication with the chip using USB protocols, as well as for JTAG debugging.
- RGB LED: Addressable RGB LED, driven by GPIO8.
  - Note that this is not a standard RGB LED, it is a [WS2812B LED][esp-hal-smartled].

[c6-devkitc]: https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/index.html
[boot-mode-selection]: https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/boot-mode-selection.html?highlight=boot%20mode
[esp-hal-smartled]: https://github.com/esp-rs/esp-hal-community/tree/main/esp-hal-smartled
