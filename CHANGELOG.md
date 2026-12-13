# Changelog

All notable changes to the **data format** of EquipAuction_OpenData (the `schema_version` field in `index.json`
and every session file) are documented in this file. New fields may be added without changing `schema_version`;
it is increased only when existing fields change meaning or are removed.

---

## [Unreleased]

### Added
- `pricing_mode` on every session (in `index.json` and in each session file): `FIRST_PRICE`, `SECOND_PRICE` or `FIRST_PRICE_DISCLOSED`. Sessions published before this change are `FIRST_PRICE`.
- `winning_price` on every item: the price the winner paid, filled only in `SECOND_PRICE` and `FIRST_PRICE_DISCLOSED` sessions for `SOLD` items; `null` otherwise.

### Changed
- `second_price_note` and `README.md` now explicitly cover all three `pricing_mode` values (`FIRST_PRICE` including single-bid `>= start_price`, `SECOND_PRICE`, and `FIRST_PRICE_DISCLOSED`), note Isekai `item_id` format (`I001One01`), and clarify that Isekai sessions settle in main-world (Persistent) Credits.
- Main-world item IDs of new sessions start with `P` (`P004Sta01`); earlier sessions keep their IDs (`004Sta01`). Isekai item IDs start with `I`.

---

## [1] - 2026-11-13

### Added
- Initial public format: `index.json` plus one JSON file per auction session.
