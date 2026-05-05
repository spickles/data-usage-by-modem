# Data Usage by Modem

Queries the Cradlepoint NetCloud Manager (NCM) APIv2 to retrieve cellular modem data usage for one
or more routers.  Results are written to a CSV file.  A matching log file is produced in the same
directory for every run.

---

## Requirements

| Dependency | Install |
|---|---|
| `ncm` | `python3 -m pip install ncm` |
| `pandas` | `python3 -m pip install pandas` |
| `requests` | installed automatically with `ncm` |

A `requirements.txt` is included.  To install all dependencies at once:

```
python3 -m pip install -r requirements.txt
```

The `ncm` version in `requirements.txt` reflects the version this script was tested against.
To upgrade `ncm` to the latest available version and test on your own:

```
python3 -m pip install --upgrade ncm
```

---

## API Keys

API keys must be available before the script runs.  They are loaded in the following priority order:

1. **OS environment variables** — set the variables below in your shell profile or session:

    ```
    X_CP_API_ID
    X_CP_API_KEY
    X_ECM_API_ID
    X_ECM_API_KEY
    ```

2. **`settings.py`** — create a `settings.py` file in the same directory as the script with a
   dictionary named `api_keys`:

    ```python
    api_keys = {
        'X-CP-API-ID':  'your-id',
        'X-CP-API-KEY': 'your-key',
        'X-ECM-API-ID': 'your-id',
        'X-ECM-API-KEY': 'your-key',
    }
    ```

---

## Usage

```
python3 data_usage_by_modem.py [options]
```

At least one of `--routers-filter`, `--group-names`, or `--group-ids` is required.

### Arguments

| Argument | Short | Description |
|---|---|---|
| `--routers-filter` | `-r` | Comma-separated list of router identifiers: name, serial number, or MAC address. Enclose in double quotes if the value contains spaces. |
| `--group-names` | `-g` | Comma-separated list of NCM group names. Group names are case-sensitive. Enclose in double quotes if a name contains spaces. |
| `--group-ids` | `-i` | Comma-separated list of NCM group IDs. |
| `--days` | `-d` | Comma-separated list of day ranges to report (1–90, default: `30`). |
| `--verbose` | `-v` | Enable DEBUG logging to the log file. |
| `--log-level` | `-l` | Explicit log level: `debug`, `info`, `warning`, `error`, or `critical`. Overrides `--verbose`. |
| `--version` | `-V` | Print the script version and exit. |

### Example

```
python3 data_usage_by_modem.py \
  --routers-filter="AER2200-778,WC2507RE000695" \
  --group-names="Your Group Name" \
  --group-ids=568379 \
  --days=30,60,90 \
  --verbose
```

---

## Output Files

Both output files share an identical timestamp (`YYYY-MM-DD_HH-MM-SS`) captured at startup so
every CSV can always be matched to its corresponding log file.

| File | Pattern | Description |
|---|---|---|
| CSV | `<script_name>_<days>_days_<timestamp>.csv` | Row 1: script version. Row 2: column headers. Row 3+: data. |
| Log | `<script_name>_<days>_days_<timestamp>.log` | Full log of the run at the configured log level. First entry is the script version. |

Both files use the Python script's own filename as the prefix (e.g. `data_usage_by_modem`),
making it immediately clear which version of the script produced the output.  For a 30-day run
the pair would look like:

```
data_usage_by_modem_30_days_2026-03-14_18-21-04.csv
data_usage_by_modem_30_days_2026-03-14_18-21-04.log
```

---

## Classes

---

### `DataUsageByModem`

Main class.  Orchestrates API queries, data assembly, and output.

#### Class Attributes

| Attribute | Description |
|---|---|
| `apiv2` | Base URL for the Cradlepoint NCM APIv2. |
| `all_routers` | Dictionary keyed by router ID that accumulates router and interface data. |
| `routers_in_group` | Temporary list used while fetching routers for a group. |
| `red`, `green`, … `reset` | ANSI terminal color codes used for console output. |

#### `__init__(days, routers_filter, group_names, group_ids, verbose, log_level)`

Initializes the object.  Captures `self.timestamp` at startup (used by both the log file and CSV
filename), loads and validates API keys, configures logging, authenticates against the API, and
stores all user-supplied filters.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `days` | `list[int]` | `[30]` | Day ranges to report. |
| `routers_filter` | `list[str]` | `None` | Router names, serial numbers, or MAC addresses. |
| `group_names` | `list[str]` | `None` | NCM group names. |
| `group_ids` | `list[str]` | `None` | NCM group IDs. |
| `verbose` | `bool` | `False` | Enables DEBUG logging when `log_level` is not set. |
| `log_level` | `str` | `None` | Explicit log level string; overrides `verbose`. |

#### `_load_api_keys()` *(static)*

Loads the four required Cradlepoint API keys.  Checks OS environment variables first, then falls
back to `settings.py`.  Raises `LogThenSystemExit` if any key is missing.

#### `bytes_to_human_readable(size_in_bytes)` *(static)*

Converts a raw byte count to a human-readable string (`MB`, `GB`, or `TB`).

#### `seconds_to_hms(seconds)` *(static)*

Converts a number of seconds to `HH:MM:SS` format.  Returns `'N/A'` if the input is `None` or
not a valid number.

#### `can_write_to_log_file()`

Tests whether the log file path is writable by attempting to open it in append mode.  Creates
parent directories if they do not exist.  Returns `True` on success; logs a warning and returns
`False` on `PermissionError` or `OSError`.

#### `_make_request(method, url, **kwargs)`

Central wrapper for all outbound HTTP requests.  Passes the call through to the `requests.Session`
object and catches `requests.exceptions.ConnectionError`, exiting with a user-friendly message if
the host cannot be reached.  All other response checking (status codes, empty data sets) is left
to the caller.

#### `compile_router_data()`

Iterates over `self.all_routers` and, for each router, fetches its modem interfaces and calls
`get_cellular_usage()` for every day range in `self.days`.  Appends the resulting usage data to
the router's `interfaces` list.  Limited to the first two modem interfaces per router.  Includes
the modem's `uptime` (converted from seconds to `HH:MM:SS` format) in the interface data.

#### `generate_router_url(_filter)`

Inspects a router filter string and returns the appropriate APIv2 query URL.  Detects serial
numbers (14-character alphanumeric pattern), MAC addresses (colon, dash, or no-separator format),
and falls back to a name-based lookup for anything else.

#### `get_cellular_usage(interface_id, days)`

Returns raw usage sample records from the NCM API for a specific modem interface over the
specified number of days.

#### `get_group_id_from_group_name(group_name)`

Looks up a group by name and returns its integer ID.  Returns `None` and logs a failure message
(including a case-sensitivity reminder) if the group is not found.

#### `get_group_name_from_group_id(group_id)`

Looks up a group by ID and returns its name string.  Returns `None` if the API returns a non-`2xx`
response (group does not exist or cannot be reached); returns `'UNKNOWN'` if the response is `2xx`
but does not contain a `name` key.

#### `get_router_info(url)`

Calls the provided URL to fetch a single router record and adds it to `self.all_routers`.  Returns
early (with an info log) if the API returns a `200` with an empty `data` list.  Raises
`LogThenSystemExit` on `KeyError` or a non-`2xx` response.

#### `get_routers_in_group_ids()`

For each group ID in `self.group_ids`, validates that the group exists via
`get_group_name_from_group_id()` before querying the NCM library.  Prints a
`Validating group ID '…' …` status line to the console and writes the result to the log file.
Raises `LogThenSystemExit` if the group ID is not found or if the group contains no routers.

#### `get_routers_in_group_names()`

For each group name in `self.group_names`, resolves the group ID via
`get_group_id_from_group_name()`.  Raises `LogThenSystemExit` immediately if the group name is
not found (including a case-sensitivity reminder) rather than proceeding to the NCM library with
a `None` ID.  Also raises `LogThenSystemExit` if the resolved group contains no routers.

#### `process_routers_filter()`

Iterates over `self.routers_filter`, generates the appropriate API URL for each entry via
`generate_router_url()`, and calls `get_router_info()` to populate `self.all_routers`.

#### `parse_log_level()`

Converts `self.log_level` (a string) to the corresponding `logging` integer constant.  Falls back
to `WARNING` for invalid values.  If no explicit level is given, uses `DEBUG` when `--verbose` is
set, otherwise defaults to `INFO`.

#### `run()`

Main entry point called after construction.  Dispatches to the appropriate router/group fetch
methods based on what filters were supplied, calls `compile_router_data()`, and finally calls
`write_to_csv()`.

#### `setup_logging()`

Configures the root logger with up to two handlers:

- **File handler** — writes at the selected log level with timestamps; ANSI color codes are stripped
  via `StripAnsiFilter`.  Created only if `can_write_to_log_file()` returns `True`.
- **Console handler** — always present; limited to `INFO` and above when a file handler exists
  (so DEBUG output stays in the file only); filtered by `ConsoleFilter`.

`charset_normalizer` debug output is suppressed unconditionally.  A commented-out line is provided
to optionally suppress `urllib3` output as well.

After the handlers are configured, the script version (`VERSION`) is written as the first entry
in the log file via `logging.info(..., extra={'file_only': True})`.

#### `verify_api_authentication()`

Makes a test `GET` request to `/api/v2/products/` to confirm the supplied API keys are valid.
Raises `LogThenSystemExit` with the offending keys and HTTP status code on failure.

#### `write_to_csv()`

Flattens `self.all_routers` into a list of rows (one per router/interface/day-range combination)
and writes them to a CSV file using `pandas`.  The filename is built from `self.script_name`,
the day ranges, and `self.timestamp` — identical in structure to the log filename, differing only
in the file extension.

The first row of the CSV contains the script version (`Script Version,<VERSION>`).  Column headers
appear on the second row and data begins on the third row.

---

### `StripAnsiFilter`

A `logging.Filter` subclass attached to the file handler.  Strips ANSI terminal color codes and
leading whitespace from log record messages so the log file contains plain text.

---

### `ConsoleFilter`

A `logging.Filter` subclass attached to the console handler.  Blocks two categories of records
from reaching the console:

- Any record whose logger name starts with `urllib3`.
- Any record that was logged with `extra={'file_only': True}`.

---

### `LogThenSystemExit`

A `SystemExit` subclass that also writes the exit message to the log before terminating.  Accepts
an optional `exc_info` keyword argument to log a full traceback via `logging.exception()`.

---

### `CustomArgParse`

An `argparse.ArgumentParser` subclass that improves the user experience for common input mistakes.

#### `parse_group_ids(group_ids)` *(static)*

Splits a comma-separated string of group IDs into a list of strings.

#### `parse_group_names(group_names)` *(static)*

Splits a comma-separated string of group names into a list.

#### `parse_routers_filter(routers_filter)` *(static)*

Splits a comma-separated string of router identifiers into a list.

#### `parse_known_args(additional_args, namespace)`

Overrides the default unknown-argument handling.  Detects when an argument value contains
unquoted spaces (the shell split the value into multiple tokens) and prints a corrected form
showing the user exactly how to re-run the command with the value in double quotes.  Truly
unrecognized flags are reported separately.

#### `valid_number_of_days(value)` *(static)*

Type function for the `--days` argument.  Parses a comma-separated list of integers and discards
any values outside the range 1–90, printing a notice for each one removed.

---

## Changelog

### v1.3.1

#### Bug fix — days >90 no longer causes a crash

**Before:** when the user specified day values entirely outside the valid range (1–90), the
`valid_number_of_days()` method stripped them from the list but the script continued with an
empty `days` list.  This eventually caused a `TypeError: must pass an index to rename` crash
inside `write_to_csv()` because no data rows were generated and `pandas` received `None` for
column headers.

**After:** `valid_number_of_days()` now raises `argparse.ArgumentTypeError` when all specified
values are outside the 1–90 range, failing argument parsing immediately with a proper error
message and usage hint.  If some values are valid and some are not, the invalid ones are removed
with a console warning and the script continues with the remaining valid days.  The per-value
warning message has also been improved to explicitly mention the API's 1–90 day limit.

#### Bug fix — empty result set no longer causes a crash

**Before:** when no routers matched the specified filters (or matched routers had no modem
interfaces), `write_to_csv()` attempted to create a DataFrame from zero rows, causing the same
`TypeError: must pass an index to rename` crash.

**After:** `write_to_csv()` now checks whether any data rows were generated before attempting
to write.  If there is no data, it logs a warning and returns early without creating a CSV file.

#### New feature — full invocation logged for debugging

The complete command-line invocation (`sys.argv` joined) is now written to the log file
immediately after the script version line.  This makes it easy to see exactly how the script was
called when a user shares their log file for troubleshooting.

#### New feature — modem uptime included in output

The `uptime` field from the net_devices API (seconds since the modem established its link) is
now included in the CSV output.  The raw seconds value is converted to `HH:MM:SS` format for
readability.  If the field is not present in the API response, `N/A` is displayed.

---

### v1.3.0

#### Bug fix — invalid group name or ID no longer pulls unintended routers

**Before:** when a group name or group ID that did not exist was supplied, the script passed
`None` (group name path) or an invalid ID (group ID path) directly to the NCM library's
`get_routers_for_group()`.  The library interpreted this as an unfiltered query and returned all
routers in the account, causing the script to process and report on routers that were never
requested.

**After:** both `get_routers_in_group_names()` and `get_routers_in_group_ids()` now validate the
group before calling the NCM library.  If the group is not found, the script exits immediately
with a clear error message and does not fetch any routers.

#### Consistent failure messaging for invalid group lookups

Both the group-name and group-ID failure paths now produce the same structure of output:

- **Console:** `Validating group [name/ID] 'X' … failure` (red), followed by the full error
  message via `logging.error`.
- **Log file:** an `INFO` entry recording the validation failure, followed by an `ERROR` entry
  with the full message.

Previously the group-name path printed an extra standalone line to the console and wrote the
case-sensitivity reminder only to the log file; the group-ID path had no `INFO`-level file log
entry at all.  The case-sensitivity reminder is now included in the `LogThenSystemExit` message
for group-name failures so it appears on both the console and in the log file.

#### `get_group_name_from_group_id()` return value change

This method now returns `None` when the API responds with a non-`2xx` status code (indicating
the group does not exist), instead of the previous `'UNKNOWN'`.  It still returns `'UNKNOWN'`
when the HTTP response is successful but the JSON body does not contain a `name` key.  Callers
that need to distinguish "group not found" from "group found but name unavailable" can now do so
by checking for `None`.

---

### v1.2.0

#### Shared startup timestamp

Previously the script generated an independent `datetime.now()` call in `__init__` for the log
filename and another inside `write_to_csv()` for the CSV filename.  Because these ran at
different times, the two filenames could differ — making it difficult to match a CSV to its log.

v1.2.0 captures a single `self.timestamp` at the very start of `__init__`.  Both the log file
and the CSV file use this same value, guaranteeing their filenames always share an identical
timestamp.

#### Removal of `--log-file` / custom log file support

v1.1.0 accepted an optional `--log-file` argument that let users specify a custom path for the
log file.  This introduced several concerns:

- Extra code to detect whether the file already existed and open it in `'w'` (overwrite) vs `'a'`
  (append) mode.
- Extra handling in `parse_known_args()` to strip quotes and normalize path separators.
- An entry in `flag_dest_map` that participated in the unquoted-spaces detection logic.
- A `self.log_file_user_supplied` boolean flag threaded through `__init__` and `setup_logging()`.

v1.2.0 removes all of the above.  The log filename is always auto-generated as
`<script_name>_<days>_days_<timestamp>.log` in the current directory, eliminating every code
path that existed only to support a user-supplied name.  The `FileHandler` always opens in
append mode, which is safe because the timestamp ensures no two runs produce the same filename.

---

### v1.1.0 and earlier

Versions v1.0.0 and v1.1.0 were authored prior to this maintainer's involvement.  Detailed
changelog entries for those versions are not available at this time.