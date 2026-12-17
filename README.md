# zoho-people-sdk

[![CI](https://github.com/madyel/zoho_sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/madyel/zoho_sdk/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/zoho-people-sdk)](https://pypi.org/project/zoho-people-sdk/)
[![Python](https://img.shields.io/pypi/pyversions/zoho-people-sdk)](https://pypi.org/project/zoho-people-sdk/)
[![Docs](https://readthedocs.org/projects/zoho-sdk-people/badge/?version=latest)](https://zoho-sdk-people.readthedocs.io/en/latest/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Unofficial Python SDK for the **Zoho People REST API**: attendance, timesheets, leave and employee records, with automatic OAuth token refresh, typed exceptions and full type hints.

> **Disclaimer:** this is a community project. It is not affiliated with, endorsed by or supported by Zoho Corporation. "Zoho" and "Zoho People" are trademarks of Zoho Corporation.

📚 **Documentation:** [zoho-sdk-people.readthedocs.io](https://zoho-sdk-people.readthedocs.io/en/latest/)

---

## Features

- **Attendance**: check-in / check-out, bulk import, user reports, entries, shift configuration
- **Timesheet**: time logs (add / edit / delete), timesheets (create / modify / approve / delete), jobs, payroll report, settings
- **Leave**: list, apply, approve, cancel; pending and approved requests; leave balance
- **Employees**: list, look up by email / employee ID / record ID, create and update
- **OAuth 2.0**: automatic access-token refresh, `from_env()` helper, multi data-centre support
- **Typed exceptions**: `ZohoPeopleAuthError`, `ZohoPeoplePermissionError`, `ZohoPeopleRateLimitError`, …
- **PEP 561**: fully typed, `py.typed` marker included

---

## Installation

```bash
pip install zoho-people-sdk
```

Requires Python 3.10+.

---

## Getting credentials

Each user needs **their own** OAuth credentials. A refresh token belongs to the Zoho account and the client that generated it, so it cannot be shared between colleagues.

1. Open the Zoho API Console for your data centre, for example
   [accounts.zoho.eu/developerconsole](https://accounts.zoho.eu/developerconsole) (EU) or
   [accounts.zoho.com/developerconsole](https://accounts.zoho.com/developerconsole) (US).
2. Create a **Self Client**. Its **Client ID** and **Client Secret** are shown in the *Client Secret* tab.
3. In the *Generate Code* tab, paste these scopes, pick a duration (for example 10 minutes) and click **Create**:

   ```
   ZOHOPEOPLE.forms.ALL,ZOHOPEOPLE.attendance.ALL,ZOHOPEOPLE.timetracker.ALL,ZOHOPEOPLE.leave.ALL
   ```

4. Exchange the generated code for a refresh token **before it expires**. The code works only once. Use the accounts domain of your data centre:

   ```bash
   curl -X POST https://accounts.zoho.eu/oauth/v2/token \
     -d grant_type=authorization_code \
     -d client_id=YOUR_CLIENT_ID \
     -d client_secret=YOUR_CLIENT_SECRET \
     -d code=YOUR_GENERATED_CODE
   ```

   Save the `refresh_token` from the response. It does not expire unless it is revoked.

---

## Configuration

Copy `.env.example` to `.env` (or export the variables):

```env
ZOHO_CLIENT_ID=1000.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
ZOHO_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
ZOHO_REFRESH_TOKEN=1000.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
ZOHO_DATA_CENTRE=EU          # US | EU | IN | AU | JP (default: US)
```

`ZOHO_DATA_CENTRE` must match the domain where the Self Client was created.

---

## Quick start

```python
from zoho_people import ZohoPeopleAuth, ZohoPeopleClient

auth = ZohoPeopleAuth.from_env()

with ZohoPeopleClient(auth=auth) as client:
    # Employees
    employees = client.employee.list()
    me = client.employee.get_by_email("mario.rossi@company.com")

    # Add a time log
    client.timesheet.add_timelog(
        user="mario.rossi@company.com",
        work_date="2026-04-25",
        hours="08:00",
        job_name="My Project",
    )

    # Pending leave requests
    pending = client.leave.get_pending(
        from_date="01-Apr-2026",
        to_date="30-Apr-2026",
    )

    # Monthly attendance report
    report = client.attendance.get_user_report(
        start_date="01/04/2026",
        end_date="30/04/2026",
        date_format="dd/MM/yyyy",
    )
```

You can also pass credentials directly:

```python
auth = ZohoPeopleAuth(
    client_id="1000.xxx",
    client_secret="yyy",
    refresh_token="1000.zzz",
    data_centre="EU",
)
```

---

## API overview

| Module                | Methods |
|-----------------------|---------|
| `client.employee`     | `list`, `get_all`, `get_by_email`, `get_by_id`, `get_by_record_id`, `create`, `update` |
| `client.attendance`   | `checkin`, `checkout`, `bulk_import`, `get_user_report`, `get_entries`, `get_shift_configuration` |
| `client.timesheet`    | `list`, `get_all`, `get_detail`, `create`, `modify`, `delete`, `approve`, `get_timelog`, `add_timelog`, `edit_timelog`, `delete_timelog`, `get_payroll_report`, `get_settings`, `get_jobs` |
| `client.leave`        | `list`, `get`, `get_balance`, `get_pending`, `get_approved_and_pending`, `apply`, `update`, `approve`, `cancel` |

See the [API reference](https://zoho-sdk-people.readthedocs.io/en/latest/api/client.html) for parameters and return types.

---

## Error handling

```python
from zoho_people.exceptions import (
    ZohoPeopleAuthError,
    ZohoPeoplePermissionError,
    ZohoPeopleRateLimitError,
    ZohoPeopleNotFoundError,
    ZohoPeopleValidationError,
    ZohoPeopleError,
)

try:
    client.timesheet.add_timelog(...)
except ZohoPeoplePermissionError:
    print("Missing role permission in Zoho People settings")
except ZohoPeopleAuthError:
    print("Invalid or expired OAuth credentials")
except ZohoPeopleRateLimitError:
    print("Rate limit hit")
except ZohoPeopleError as e:
    print(f"API error {e.status_code}: {e.message}")
```

---

## Troubleshooting

| Error | Likely cause |
|-------|--------------|
| `Token refresh failed: invalid_code` | The refresh token does not match the client ID / secret, belongs to another user, or was revoked. Generate a new one (see [Getting credentials](#getting-credentials)). |
| `Token refresh failed: invalid_client` | Wrong client ID or secret, or wrong `ZOHO_DATA_CENTRE`. |
| Timeout on `accounts.zoho.*` | Network or proxy issue, or wrong data centre. |
| `ZohoPeoplePermissionError` | The OAuth scope is missing, or your Zoho People role does not allow the operation. |

---

## Data centres

| Region    | Code | Accounts URL           | People URL            |
|-----------|------|------------------------|-----------------------|
| US        | `US` | `accounts.zoho.com`    | `people.zoho.com`     |
| Europe    | `EU` | `accounts.zoho.eu`     | `people.zoho.eu`      |
| India     | `IN` | `accounts.zoho.in`     | `people.zoho.in`      |
| Australia | `AU` | `accounts.zoho.com.au` | `people.zoho.com.au`  |
| Japan     | `JP` | `accounts.zoho.jp`     | `people.zoho.jp`      |

---

## Contributing

1. Fork the repository and create a branch: `git checkout -b feature/my-feature`
2. Install dev dependencies: `pip install -e ".[dev]"`
3. Run tests: `pytest`
4. Lint: `ruff check src/`
5. Open a pull request

See [CHANGELOG.md](CHANGELOG.md) for release notes.

---

## License

[MIT](LICENSE) © 2026 madyel83
