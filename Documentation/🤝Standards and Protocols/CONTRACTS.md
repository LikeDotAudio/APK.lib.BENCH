# LIB.BENCH contracts

Every line number is in `SRC/`. The crate has no environment variables, no ports, no CLI and no config keys.

## Public Rust API

| Item | Kept at |
|---|---|
| `device_doc::DocStore` (`new`, `global`, `put`, `patch`, `forget`, `get`, `distrust`, `adopt`) | `src/device_doc.rs:60-139` |
| Free `put`, `patch`, `forget`, `get`, `distrust`, `adopt` (all on the global store) | `src/device_doc.rs:148-165`, `:337-347` |
| `from_pairs`, `parse`, `text` | `src/device_doc.rs:168`, `:174`, `:182` |
| `is_placeholder_serial`, `usable_serial`, `now_secs` | `src/device_doc.rs:226`, `:232`, `:237` |
| `same_instrument`, `is_fresh`, `claims_presence`, `stale_fields`, `distrust_fields` | `src/device_doc.rs:251-335` |
| `dev_id::dev_id(resource, serial)` | `src/dev_id.rs:27` |
| `declared::{Declared, sheets, model_directory, komand_scpi, declared_devices}` | `src/declared.rs:36-204` |
| `trigger::is_truthy(payload)` | `src/trigger.rs:12` |

Constants: `VERIFIED_TTL_SECS = 300` (`src/device_doc.rs:205`), `VERIFIED_AT = "verified_at"` (`:208`), `LEGACY_LEAVES` (26 old leaf names, `:42`).

## Bus payload: one device, one retained document

The crate does not connect to a broker. It defines the payload that its users publish on `APK.audio/System/Protocols/visa/Device/<Type>/<Model>/Dev<id>` (`src/device_doc.rs:15-24`).

- The node holds one JSON object, retained. `…/Write` and `…/Read` below it are the command and reply channels.
- An empty payload means that the device is gone.
- A field with nothing to say is absent. `null` and `""` are removed before publication (`:142`).
- Fields the crate reads or writes: `manufacturer`, `model`, `serial`, `raw_idn`, `resource`, `connected`, `reachable`, `status`, `last_online`, `online_since`, `verified_at`.
- A document that loses trust gets `connected: 0`, `reachable: 0`, `status: "stale"`, no `online_since`, and `last_online` = the last verification time (`:322-335`).

## Device id

`src/dev_id.rs:27-101`. The result is always one safe topic segment (letters, digits, `-`, `_`).

| Resource | Id |
|---|---|
| `TCPIP::<gw>::gpib7,16::INSTR` | `Dev716` |
| `TCPIP::<gw>::gpib7,30,1::INSTR` | `Dev730-1` |
| `GPIB0::22::INSTR` | `Dev022` |
| `ASRL/dev/ttyUSB0::INSTR` | `DevttyUSB0` |
| `USB0::<vendor>::<product>::<serial>::INSTR` | `Dev<serial>` |
| `USB0::<vendor>::<product>::INSTR` | `Dev<vendor>-<product>` |
| `TCPIP::<host>::INSTR` with a usable serial | `Dev<serial>` |
| `TCPIP::<host>::INSTR` without one | `Dev<host with dots as hyphens>` |

## Serial validity

A serial is a placeholder when the trimmed text is all `0` characters (empty included) or is `none`, `n/a`, `na` or `unknown`, in any case. The data form is `vectors/usable_serial.json` (version 1). It is the same rule as `apkaudio_contracts::identity::is_placeholder_serial` in the monorepo `contracts/`. NODE.BareMetal tests its Python side against the same file.

## Press trigger

`is_truthy` accepts `{"value": x}` or a bare value. True values are a number other than zero, `true`, `"1"`, `"true"` and `"scan"` (`src/trigger.rs:12-22`).

## File formats read

Directory given by the caller: `<library>/<family>/<model directory>/`.

- `<Model>.gui` (JSON): keys `type`, `manufacturer`, `notes`, `declared.resource`, `declared.listen_only`, `declared.on_connect` (`src/declared.rs:150-204`). The first sheet for a model key wins, in sorted order (`:62-109`). A vendor prefix is not part of the key (`HP_3235` is `3235`, `:50`).
- `<Model>.komand` (JSON): tables `do`, `set`, `rig`, `nab`; each command has `scpi` (`:131-146`).

## External standards

VISA resource strings (`TCPIP`, `GPIB`, `ASRL`, `USB`) and the IEEE 488.2 `*IDN?` identity answer.
