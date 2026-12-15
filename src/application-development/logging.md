# Logging

Logging is a crucial aspect of embedded systems development, providing visibility into the system's behavior and aiding in debugging and monitoring. In the Rust ecosystem, two prominent logging frameworks are commonly used: [`defmt`][defmt] and [`log`][log].

Regardless of which of the following tools you choose to use when generating your project, [`esp-generate`][esp-generate] will make sure that everything is set up correctly, so that the end user only has to adapt the logging tool used to their needs.

When flashing with `espflash`, we offer [`esp-log`] as the backend for both frameworks. It writes to UART or USB Serial/JTAG, and requires the `unstable` feature of `esp-hal`. When flashing with `probe-rs`, log messages are sent over Real Time Transfer (RTT) instead.

> [!NOTE]
> `esp-println` is deprecated in favor of `esp-log`.

## `defmt`

[`defmt`][defmt] is a highly efficient logging framework designed for resource-constrained environments, such as embedded systems. It offers compact, binary-encoded log messages, reducing the overhead associated with traditional string-based logging. For more information, see the [`defmt` documentation][defmt-documentation]. Both `espflash` and `probe-rs` can decode `defmt` messages. The log level is selected at build time with the `DEFMT_LOG` environment variable, see [filtering].

## `log`

The [`log`][log] crate is a widely adopted logging facade in the Rust community. It defines a set of macros (`info!`, `warn!`, `error!`, etc.) to capture log messages at various levels. [`esp-log`] implements a [logger], but you are free to implement your own logger if you wish. With `esp-log`, the log level is selected at build time with the `ESP_LOG` environment variable, for example `ESP_LOG=info,my_crate::net=debug`.

[log]: https://crates.io/crates/log
[defmt]: https://crates.io/crates/defmt
[defmt-documentation]: https://defmt.ferrous-systems.com/introduction
[filtering]: https://defmt.ferrous-systems.com/filtering#filtering
[esp-generate]: ./../getting-started/tooling/esp-generate.md
[logger]: https://docs.rs/log/latest/log/#implementing-a-logger
[`esp-log`]: https://github.com/esp-rs/esp-hal/tree/main/esp-log
