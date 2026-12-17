# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-17

### Added
- Python 3.13 support: trove classifier and CI test matrix

### Changed
- Sphinx docs read the release number from `zoho_people._version` instead of a hard-coded value

## [0.1.1] - 2026-12-17

### Added
- GitHub Actions CI: ruff and mypy (strict), tests on Python 3.10 / 3.11 / 3.12, package build check
- Documentation published on GitHub Pages in English and Italian: https://madyel.github.io/zoho_sdk/ (linked from the PyPI page)

### Changed
- Code passes `ruff check` and `mypy --strict`; annotations inside classes that define a `list` method now use `builtins.list`
- README rewritten: unofficial disclaimer, credential setup guide, API overview and troubleshooting
- Project URLs now point to https://github.com/madyel/zoho_sdk
- Package version is read from `zoho_people._version`

### Removed
- Placeholder author email from package metadata
- `zoho-people` console command and `python -m zoho_people` entry point: they ran a local `main.py` script that is not part of the package
- `termcolor` and `python-dotenv` dependencies, which the library does not use

## [0.1.0] - 2026-04-27

### Added
- `ZohoPeopleAuth` — OAuth 2.0 with automatic token refresh and `from_env()` helper
- `ZohoPeopleClient` — core HTTP client with retry, rate-limit handling and context manager support
- `AttendanceAPI` — check-in / check-out, bulk import, user report, shift configuration
- `TimesheetAPI` — add time logs, create and submit timesheets for approval
- `LeaveAPI` — list, apply, approve, cancel leave requests; leave balance report
- `EmployeeAPI` — list, search by email / ID, create and update employee records
- Typed exceptions: `ZohoPeopleAuthError`, `ZohoPeoplePermissionError`, `ZohoPeopleRateLimitError`, `ZohoPeopleNotFoundError`, `ZohoPeopleValidationError`
- Multi data-centre support: US, EU, IN, AU, JP
- PEP 561 `py.typed` marker — full type hint support
- Sphinx documentation with English and Italian translations
- Read the Docs integration (`.readthedocs.yaml`)
- GitHub Actions CI — lint (ruff, mypy) + test matrix (Python 3.10 / 3.11 / 3.12)

### Known Limitations
- Attendance write API requires *"Check-in/Check-out"* or *"Regularize Attendance"* permission enabled in Zoho People → Settings → Attendance → Permissions
