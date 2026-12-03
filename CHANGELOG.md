# Changelog

All notable changes to the **data format** of EquipAuction_OpenData (the `schema_version` field in `index.json`
and every session file) are documented in this file. New fields may be added without changing `schema_version`;
it is increased only when existing fields change meaning or are removed.

---

## [Unreleased]

### Added
- _None yet_

### Changed
- Main-world item IDs of new sessions start with `P` (`P004Sta01`); earlier sessions keep their IDs (`004Sta01`). Isekai item IDs start with `I`.

---

## [1] - 2026-11-13

### Added
- Initial public format: `index.json` plus one JSON file per auction session.
