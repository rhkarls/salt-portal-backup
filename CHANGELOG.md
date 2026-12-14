# Changelog

[0.2.3] - unreleased
- Update to support WIT 1.6
- Support python 3.15
- Note that the web interface as change and rebranded fully to WIT instead of Salt Portal

[0.2.2] - 2026-09-24
- Update to support salt portal 1.5.0
- Update dependencies
- Fix bug with newer version of salt portal (1.5.0) which changed timestamp format in html tables

[0.2.1] - 2026-06-10
- Fix bug with newer version of salt portal (1.0.2) which changed header names in exported measurement data

[0.2.0] - 2026-05-01
- Add support for python 3.14
- Drop support for python 3.9 and 3.10
- Update to support salt portal 1.0.2
- Update the database schema to version 2 to support new outputs from salt portal. Most importantly:
  - Flag for upstream probes
  - Mass of salt and cft used per measurement
- Update dependencies
- Use ruff for code formatting

[0.1.1] - 2025-01-14

- Drop support for python 3.8
- Add support for python 3.13
- Fix bug with newer version of salt portal (0.6.3) which changed header names in exported meeasurement data

[0.1.0] - 2024-08-27

- First release