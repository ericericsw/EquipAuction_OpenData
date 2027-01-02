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
- The repository moved to <https://github.com/hv-auto-shop/EquipAuction_OpenData>. Paths and file contents are unchanged and the old address still redirects, but please update the address your program reads.
- `second_price_note` and `README.md` now explicitly cover all three `pricing_mode` values (`FIRST_PRICE` including single-bid `>= start_price`, `SECOND_PRICE`, and `FIRST_PRICE_DISCLOSED`), note Isekai `item_id` format (`I001One01`), and clarify that Isekai sessions settle in main-world (Persistent) Credits.
- Main-world item IDs of new sessions start with `P` (`P004Sta01`); earlier sessions keep their IDs (`004Sta01`). Isekai item IDs start with `I`.
- When a session number is reused within the same year (Isekai season reset restarting at `I001`), the later session is published as `<year>/<world>/<NNN>-<YYYYMMDD>.json` instead of overwriting the earlier one. Always use the `path` given in `index.json`.

### Fixed
- A published session no longer disappears from `index.json` for a while when its file is being re-uploaded and that upload fails.
- `README.md` wrongly said that no identity except the winner's is published. Every item has always included the seller's display name (`seller`); what is not published is the identity of any bidder other than the winner. The data itself is unchanged.

---

## [1] - 2026-11-13

### Added
- Initial public format: `index.json` plus one JSON file per auction session.
