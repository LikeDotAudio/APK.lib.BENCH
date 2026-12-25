# LIB.BENCH development ideas

These are directions that the code, its comments and its history show. Work items are only in the monorepo `roadmap.htm`.

## Share the shape, not the driver

The crate was cut out of the VISA driver so that the orchestrator does not link an instrument driver to read one JSON object (`SRC/Cargo.toml:8-12`). The same idea applies to any new pair of writer and reader.

## Rules as data

The serial rule is a JSON file that Rust and Python both test against (`SRC/vectors/usable_serial.json`). A rule that lives in data can be checked by every language. The file says to widen the root contract first and never one copy.

## Owned state

`DocStore` became an owned value so that two components in one process do not share documents by accident (`SRC/src/device_doc.rs:51-58`). The global functions stay for old callers.

## A model describes its behaviour; a person names the unit

Since 2026-11-04 a `declared` block without `resource` describes how a model behaves. A person says which box it is in `INSTRUMENTS/_komand/declared.json` (`SRC/src/declared.rs:158-163`).

## Tests that cannot skip in silence

The fixture library in `SRC/fixtures/library/` replaced a test that looked for a sibling repository and skipped when it was not there (`SRC/src/declared.rs:209-213`).
