# LIB.BENCH character

## What it cares about

That two processes never disagree about the same instrument. The crate is small and strict. It has one dependency and says why in its manifest: "a reader of the bench must not inherit what it takes to drive one" (`SRC/Cargo.toml:13-14`).

## Its voice

The comments tell the accident first and the rule second.

- On the old topic layout: "every leaf somebody forgot (`status_bit`, `error`, `last_seen`, `presence_topic`) survived as a fossil" (`SRC/src/device_doc.rs:9-11`).
- On naming: "two 54641Ds on one gateway swapped `Dev0` and `Dev1` from pass to pass and a command for one ran on the other" (`SRC/src/dev_id.rs:7-8`).
- On trust: "NOTHING IS TRUSTED FOR LONGER THAN THIS." (`SRC/src/device_doc.rs:197`).
- On a serial of `0`: "the query failing politely, not a serial" (`SRC/src/device_doc.rs:213-214`).
- On a button: "the button at rest is not a press" (`SRC/src/trigger.rs:35`).

## Odd choices and their scars

| Choice | Scar |
|---|---|
| A meter is named for its GPIB address, a LAN unit for its serial. | A GPIB address is a cable the user wired. A LAN address is a lease (`dev_id.rs:20-23`). |
| A scan is "a clean slate": all presence is withdrawn at once. | The DHCP reshuffle of 2026-09: a generator moved and a Chromecast took its old address (`device_doc.rs:199-203`). |
| A switch matrix can be declared by hand. | It takes commands and answers none, so a probe "concludes it is absent while it sits there routing audio" (`declared.rs:6-9`). |
| `on_connect` names commands, never SCPI. | "writing them twice is how the two drift apart" (`declared.rs:174-176`). |
| `patch` will not invent a device. | It would make "a row with nothing but `reachable = 0`" (`device_doc.rs:88-90`). |
