# LIB.BENCH manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

LIB.BENCH is a Rust library with the crate name `apkaudio-bench`. It holds the words that the VISA plugin and the panel builder share. It has no program, no screen, no port, and no bus connection.

The library gives four things:

- the JSON document for one instrument (`device_doc`);
- the `Dev<id>` name of an instrument in a topic (`dev_id`);
- the list of declared instruments that a scan cannot find (`declared`);
- the rule that tells if a button press means "go" (`trigger`).

## Before you start

- You must have a Rust tool chain that supports edition 2024.
- The only dependency is `serde_json`.
- To build inside the engine workspace, you must have the APK.audio monorepo.

## Use the library

1. Add the crate to the `Cargo.toml` of your program.
2. Give a path dependency or the Git tag `bench-v2.0.0`.
3. Publish the string that `put` or `patch` returns as one retained message.
4. Name the device with `dev_id(resource, serial)`.
5. Call `is_fresh` before you show a device as present.
6. Call `declared_devices` with the path of the instrument library.

## Run the tests

1. Open a terminal in `SRC/`.
2. Run `cargo test`.
3. Read the result. All tests must pass.

## Declare an instrument that does not answer

A scan finds only instruments that answer `*IDN?`. A switch matrix such as the HP 3235 does not answer.

1. Open the sheet `<Model>.gui` of the model.
2. Add a `declared` object with a `resource` string.
3. Set `listen_only` to `true` if the unit sends no replies.
4. Put command names in `on_connect`. Each name must exist in `<Model>.komand`.

A `declared` object without `resource` describes the model only. The library does not list it.

## Screenshot

The library has no interface. This picture shows the real content of the serial rule file that the tests read.

![The serial rule vectors: placeholder spellings and identities](../%F0%9F%93%B8Shots/usable-serial.png)

*Output of a Python command that prints `SRC/vectors/usable_serial.json`.*

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A device shows as stale. | The last proof of identity is older than 300 s. | Run a scan so that the unit answers `*IDN?` again. |
| `patch` returns nothing. | The store does not hold the device, or no field changed. | Publish the full document with `put` first. |
| A declared instrument is missing. | The `declared` object has no `resource`, or the sheet has no `type`. | Add the missing key. |
| A command is missing on connect. | The `.komand` table has no command with that name. | Correct the name in `on_connect`. |
| Two units have the same name. | Both are LAN units without a serial on one host. | Give each unit a different address. |

## Limits

- The library does not speak to an instrument.
- It does not speak to the message broker.
- The free functions use one store for the full process.
- `declared` reads files. It does not watch them for changes.
