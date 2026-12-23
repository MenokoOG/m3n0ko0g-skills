# Changelog

All notable changes to M3n0ko0g skills are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-12-23

### Added

- MCP tool `get_receipt_tool`. It returns the receipt source in Python or
  TypeScript as text, so the code is read before anyone saves it. The server
  takes a language, never a path, and does not write or run the file.
- The MCP bundle now carries `skills/receipt/`.

### Changed

- The receipt code moved from `tools/receipt/` to `skills/receipt/`. Links to
  the old folder need updating.
- CI runs on Ubuntu 24.04. GitHub's newer default image has no Python 3.9 build.

### Changed

- Agent project files (`PROJECT.md`, `log/`) are no longer tracked. They stay local and are listed in `.git/info/exclude`. Earlier commits still hold them in history.
- Removed em dashes from skills, docs, code comments and the game. Bundles and `index.json` rebuilt.
- Two earlier skills repositories are merged into
  this one. The repository carries the 12 skills, the MCP server, both scouts,
  the receipt tools in Python and TypeScript, and the FINAL AUTHORITY game.
- Rebranded to M3n0ko0g. The scout is `m3scout`, the env var is
  `M3N0KO0G_SKILLS_DIR`, and the receipt header is
  `--- M3n0ko0g skill receipt ---`.
- Copyright holder is Lawrence Jefferson II.

## [0.1.0] - 2026-08-08

First release of the free tier, from the earlier free-skills repository:
`hot-path`, `what-did-i-agree-to`, the receipt convention, the receipt tools
and FINAL AUTHORITY. The 2026-09-14 release added ten more skills, the MCP
server and the scouts.
