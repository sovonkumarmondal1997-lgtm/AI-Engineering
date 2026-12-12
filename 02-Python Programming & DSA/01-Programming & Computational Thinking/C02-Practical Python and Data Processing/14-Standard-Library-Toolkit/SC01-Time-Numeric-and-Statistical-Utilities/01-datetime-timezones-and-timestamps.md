# 01 — Datetime, Timezones and Timestamps

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C02-Practical Python and Data Processing/` |
| Module | `14-Standard-Library-Toolkit/` |
| Subcategory | `SC01-Time-Numeric-and-Statistical-Utilities/` |
| Scheduled position | Category 33/88 · Module 01/26 |
| Technical baseline | Python 3.13; standard library, plus timezone data where needed |
| Suggested study time | 4–6 focused hours, including independent practice (estimate) |
| Learner status | Not assessed |

## 1. Purpose and learning outcomes

Imagine an AI service receives an inference request in Kolkata at 05:30, a server in London records 00:00 UTC, and a monitoring service records a Unix timestamp. Are these three different events? They may describe the same instant. If you compare their displayed clock readings instead of their instants, you could misorder requests, compute incorrect daily totals, or leak future information into a training dataset.

This lesson teaches you to model calendar dates, local clock readings, absolute instants and durations using Python's standard library. It is the first scheduled lesson of Module 14: rather than writing your own calendar and timezone engine, select documented utilities and validate their inputs. The skill builds on earlier text parsing, function design, error handling and structured records. You will reuse it in the standard-library file and time toolkit, log investigation, data-quality pipelines and ML engineering.

By the end, independently demonstrate that you can:

- Choose `date`, `time`, `datetime`, `timedelta`, fixed-offset `timezone` and rule-based `ZoneInfo` appropriately.
- Construct, inspect, parse, format and perform arithmetic on dates and datetimes; identify invalid values.
- Explain UTC, offsets, named timezones and the naive/aware distinction; convert an instant without changing it.
- Interpret Unix seconds, milliseconds, microseconds and nanoseconds with explicit unit and precision contracts.
- Detect repeated and missing local times, explain `fold`, and reject unresolved local input rather than guessing.
- Normalize and chronologically sort three offset-bearing events, preserving source meaning and reporting invalid inputs.
- Write meaningful tests and defend your design, including timezone database and platform limitations.

### 1.1 Prerequisite diagnostic

| Skill | Try without AI | Revision if blocked |
|---|---|---|
| Strings, integers, floats | Split `"2025-01-01"`; explain `1000 / 1000` vs `1000 // 1000`. | Module 02, numeric and string lessons |
| Functions, loops and sorting | Sort a list of dictionaries by an integer field with `sorted(..., key=...)`. | Modules 03–05 |
| Validation and exceptions | Write a function that rejects a non-string with `TypeError` and malformed text with `ValueError`. | Module 06, boundary validation |
| Text and structured data | Explain the difference between a JSON string and a Python object; read UTF-8 text. | Module 07, especially 07.05 encodings/newlines and 07.04 JSON |
| Execution and imports | Save a script, import a standard module and run it using the intended interpreter. | Module 08 import/environment bridge; Computer Fundamentals terminal basics |
| Tests | Describe an expected result before running code; run a simple `unittest` case. | Module 09 testing/debugging bridge |

If any check fails, revise that specific skill first. You do not need advanced OOP, databases, pandas, networking, concurrency or machine learning for this lesson. Method calls such as `d.isoformat()` simply call an operation on an object; class design is taught separately.

### 1.2 Study workflow

Read a section → predict its output on paper → run its example in a fresh script → change one input → observe and explain the change → complete guided activities → solve independent exercises without AI → perform mastery verification. Save evidence separately in your own scratch workspace. Do not create new curriculum folders.

## 2. Safe and reproducible environment

Use a private local scratch directory outside the canonical curriculum tree. All inputs below are fictional or fixed historical calendar examples, not actual user records. No cloud, external API, production dataset, administrator access or paid service is required. Run only the supplied or self-reviewed code. Keep each exercise below 100 synthetic records, each timestamp at most 40 characters, and stop a normal demo if it runs unexpectedly longer than 10 seconds (a lab limit, not a measured runtime guarantee). No file writes are needed beyond saving your own scratch scripts. Do not change the OS timezone or system clock.

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(platform.platform())"
python -c "from zoneinfo import ZoneInfo; print(ZoneInfo('Asia/Kolkata')); print(ZoneInfo('America/New_York'))"
```

The first two commands identify your interpreter and OS. On Windows, use `py -3.13` instead of `python` if that is how your installation is configured. The third checks timezone data availability. If it fails with `ZoneInfoNotFoundError`, verify the key and data availability. Use an isolated, user-owned virtual environment if installing data is necessary:

```bash
python -m venv .venv
```

Activate using the command for your own shell, or call `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows. Only if authorized to install from your approved package index, install `tzdata` in that environment (`python -m pip install tzdata` using the environment's interpreter). Record its installed version; pin a reviewed version for repeatable project work. Installation downloads a package and changes the local environment; do not run it with administrator privileges. If unavailable or unauthorized, complete fixed-offset examples offline and mark all named-zone/DST exercises blocked. Never substitute a guessed fixed offset for a named zone.

**Timezone data provenance:** `zoneinfo` prefers available IANA data files on its search path, then the first-party `tzdata` package if needed. The package is an external data dependency, not the standard library module itself. An installed package version does not prove it was used. Record the OS timezone database release from its package metadata (on many Linux systems, the first line of `/usr/share/zoneinfo/tzdata.zi` gives the IANA release), or the package version if that is the actual data source. Record `zoneinfo.TZPATH`, zone keys and any relevant environment overrides; if you cannot establish provenance, write `unknown`, not a guessed release. Rules can change between deployments. Restart the process after approved timezone-data updates rather than manipulating caches mid-lab.

All Python blocks labeled **Run** are standalone except the explicitly linked guided module/test pair. Outputs are expected values to compare against your own execution, not claims about your machine.

## 3. Mental model — four different meanings of time

| Concept | Example | What is missing? |
|---|---|---|
| Calendar date | 2025-01-01 | No clock time or zone |
| Wall-clock reading | 09:30 | No date or unique instant |
| Local date and time | 2025-01-01 09:30 | No timezone/offset unless explicitly supplied |
| Instant | 2025-01-01T04:00:00Z | A point on the UTC timeline; local displays may differ |
| Duration | 90 seconds | No starting or ending instant |

A date is appropriate for a birthday; a time-of-day for opening hours; an aware datetime for an API event; a duration for a difference between two known instants. Do not turn a date-only field into midnight UTC unless the data contract explicitly requires it.

UTC (Coordinated Universal Time) is the common time reference. An offset is the local clock minus UTC at a specific instant. A named timezone represents a collection of historical and future-known offset rules, not just a number. A Unix timestamp is a numeric representation relative to an epoch.

```text
                 SAME INSTANT
UTC timeline     2025-01-01 00:00 +00:00
                      | + 05:30
Kolkata display  2025-01-01 05:30 +05:30
                      | same instant, different display
New York display 2024-12-31 19:00 -05:00
```

A **clock** is a mechanism for obtaining time. A wall clock can be adjusted and is used to label events; a monotonic clock is used for measuring elapsed execution and does not go backwards by design. The detailed choice of monotonic and performance counters belongs to [05-time-monotonic-perf-counter-and-duration-measurement.md](05-time-monotonic-perf-counter-and-duration-measurement.md). Here, distinguish a mathematical duration between recorded instants from measuring how long a running program took.

## 4. The `datetime` module — foundational objects

The module exposes classes (types of objects) rather than making all time values interchangeable.

| Type | Constructor or example | Main purpose |
|---|---|---|
| `date` | `date(2025, 1, 1)` | Gregorian calendar date |
| `time` | `time(9, 30, 15)` | Time of day, optional `tzinfo` |
| `datetime` | `datetime(2025, 1, 1, 9, 30)` | Date and time together |
| `timedelta` | `timedelta(days=1, minutes=30)` | Difference or fixed duration |
| `timezone` | `timezone(timedelta(hours=5, minutes=30))` | Fixed UTC offset |
| `tzinfo` | Used as an attribute/base class | Interface for timezone information |
| `ZoneInfo` (separate module) | `ZoneInfo("Asia/Kolkata")` | IANA timezone rules |

A Python `datetime` uses calendar fields from year 1 to 9999, months 1–12, valid days in month, hours 0–23, minutes and seconds 0–59 and microseconds 0–999999. The idealized Gregorian calendar is extended backward before its historical adoption. Python does not represent a leap second as `second=60`. These objects are immutable; operations such as `replace` create new values. At the conceptual level, `datetime` holds fields and a timezone reference, not necessarily a stored epoch number. `timedelta` normalizes its stored components to days, seconds and microseconds. Exact memory layout and C implementation are not portable language guarantees.

### 4.1 Create, inspect and combine

**Run — E01.**

```python
from datetime import date, time, datetime

calendar_day = date(2025, 1, 1)
clock = time(9, 30, 15)
meeting = datetime.combine(calendar_day, clock)
print(calendar_day.isoformat())
print(clock.isoformat())
print(meeting.isoformat())
print(meeting.year, meeting.month, meeting.day, meeting.hour)
print(meeting.date(), meeting.time())
print(calendar_day.weekday())  # Monday = 0
print(calendar_day.replace(day=2), calendar_day)
try:
    date(2025, 2, 29)
except ValueError:
    print("invalid calendar date")
```

Expected output:

```text
2025-01-01
09:30:15
2025-01-01T09:30:15
2025 1 1 9
2025-01-01 09:30:15
2
2025-01-02 2025-01-01
invalid calendar date
```

Trace: `date()` checks the calendar, `time()` checks the clock fields, `combine()` assembles them, and `replace()` returns a distinct date value. 2025 is not a leap year. Gregorian leap-year rule: divisible by 4, except century years not divisible by 400. 2000 was a leap year; 1900 was not. Do not implement this yourself when the standard type can validate it.

`date.today()` gives the host's current local date. `datetime.now()` with no timezone returns a naive local reading. Use `datetime.now(timezone.utc)` to capture an aware current UTC instant. These calls vary with the clock; use fixed fixtures in deterministic tests. `datetime.utcnow()` and `utcfromtimestamp()` are deprecated since Python 3.12 and return naive values; use the aware alternatives.

## 5. Naive and aware datetimes

Naive means a datetime does not identify a timezone offset. Precisely, awareness requires a non-`None` `tzinfo` and a non-`None` result from `utcoffset()`. Even an aware object constructed from an invalid local time in a DST gap can be semantically invalid; awareness is not a full validation check.

```text
2025-01-01 05:30          naive: source timezone unknown
2025-01-01 05:30 +05:30   aware: fixed offset supplied
2025-01-01 00:00 +00:00   aware: same instant as above
```

### 5.1 Fixed offsets and UTC conversion

Calculate manually: local 05:30 minus offset +05:30 = 00:00 UTC. For an offset of −05:00, local 19:00 plus five hours = next day's 00:00 UTC. UTC conversion can cross midnight, months or years.

**Run — E02.**

```python
from datetime import datetime, timedelta, timezone

naive = datetime(2025, 1, 1, 5, 30)
india_offset = timezone(timedelta(hours=5, minutes=30))
aware = datetime(2025, 1, 1, 5, 30, tzinfo=india_offset)
utc_value = aware.astimezone(timezone.utc)
print(naive.tzinfo, naive.utcoffset())
print(aware.isoformat(), aware.utcoffset())
print(utc_value.isoformat())
print(aware == utc_value)
try:
    print(naive < aware)
except TypeError:
    print("cannot order naive and aware datetimes")
print(naive == aware)
```

Expected output:

```text
None None
2025-01-01T05:30:00+05:30 5:30:00
2025-01-01T00:00:00+00:00
True
cannot order naive and aware datetimes
False
```

`timezone.utc` and the alias `datetime.UTC` (module constant, added in 3.11) represent UTC. A fixed offset must be strictly between −24 and +24 hours. It does not implement historical or future DST rules.

### 5.2 Attachment is not conversion

**Run — E03.**

```python
from datetime import datetime, timezone

source = datetime.fromisoformat("2025-01-01T05:30:00+05:30")
converted = source.astimezone(timezone.utc)
relabeled = source.replace(tzinfo=timezone.utc)
print(converted.isoformat())
print(relabeled.isoformat())
print((relabeled - converted).total_seconds())
```

Expected: `2025-01-01T00:00:00+00:00`, `2025-01-01T05:30:00+00:00`, `19800.0`, one per line.

`astimezone(target)` changes the clock fields to represent the original instant in the target zone. `replace(tzinfo=...)` keeps clock fields and changes the attached interpretation. It is legitimate only when a source contract establishes what those fields mean (e.g., trusted legacy values documented as UTC), and named-zone local times must be validated. Never silently attach UTC or the computer's local zone to unknown naive input. A naive `.astimezone()` or `.timestamp()` may assume system local time; that is dangerous at ingestion boundaries.

## 6. Named timezones with `zoneinfo`

`ZoneInfo` loads IANA timezone rules identified by a key, such as `Asia/Kolkata` or `America/New_York`. The same named zone can have different UTC offsets at different dates. Fixed-offset +05:30 is suitable for interpreting an already offset-bearing timestamp; named Kolkata rules are suitable for converting instants for a Kolkata business calendar. Abbreviations such as `IST` and `CST` can be ambiguous. Use a documented IANA key instead of interpreting an abbreviation.

**Run — E04.**

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo, ZoneInfoNotFoundError

instant = datetime(2025, 1, 1, tzinfo=timezone.utc)
for key in ("Asia/Kolkata", "America/New_York"):
    zone = ZoneInfo(key)
    print(key, instant.astimezone(zone).isoformat())
new_york = ZoneInfo("America/New_York")
for month in (1, 7):
    local = datetime(2025, month, 1, 12, tzinfo=new_york)
    print(local.isoformat())
try:
    ZoneInfo("Example/Not_A_Zone")
except ZoneInfoNotFoundError:
    print("unknown zone")
```

Expected (with the applicable IANA rules):

```text
Asia/Kolkata 2025-01-01T05:30:00+05:30
America/New_York 2024-12-31T19:00:00-05:00
2025-01-01T12:00:00-05:00
2025-07-01T12:00:00-04:00
unknown zone
```

Mechanism: the timezone object supplies offset and DST information for date/time fields and converts from UTC according to transition data. Python does not ask an internet service for each conversion. Zone keys are not necessarily serialized by `.isoformat()`; if the named zone matters for scheduling or audit, store it separately. Avoid loading arbitrary timezone file paths; for a public application use an approved set of zone keys and validate configuration on startup.

## 7. Parsing and formatting

Parsing converts text to a structured value; formatting converts a value to text for transport or display. ISO 8601 provides standardized date/time representations; RFC 3339 is an internet timestamp profile. Python's ISO parser accepts some other forms too, and does not implement every possible ISO representation. Successful parsing is not the same as meeting an API's schema.

| Method | Argument | Returns / failure |
|---|---|---|
| `date.fromisoformat(s)` | Supported ISO calendar text | `date`; `ValueError` on invalid text |
| `time.fromisoformat(s)` | Supported ISO clock text | `time`; `ValueError` |
| `datetime.fromisoformat(s)` | Supported ISO datetime text | naive or aware `datetime`; `ValueError` |
| `datetime.strptime(s, fmt)` | Text and specified format | `datetime`; `ValueError` on mismatch |
| `dt.strftime(fmt)` | Formatting directives | `str`; some directives platform/locale dependent |
| `dt.isoformat(timespec=...)` | Output precision | `str`; invalid timespec raises `ValueError` |

The `T` separates date and time. `Z` denotes UTC; `+05:30` is a signed offset. Missing offset means the value is naive unless an independent source contract supplies its interpretation. On Python 3.13, `fromisoformat` supports `Z`; broad ISO parsing expanded in 3.11. `strptime` is useful when a known external format is not ISO. Do not guess between `01/02/2025` as January 2 or February 1.

| Directive | Meaning | Example |
|---|---|---|
| `%Y`, `%m`, `%d` | Year, month, day | `2025`, `01`, `02` |
| `%H`, `%M`, `%S` | 24-hour, minute, second | `09`, `05`, `07` |
| `%f` | Microsecond fraction | `123456` |
| `%z` | Numeric UTC offset | `+0530` |
| `%Z` | Timezone name (limited parsing) | `UTC` |

`%m` is month, `%M` is minute. Include a year when parsing calendar dates; Python 3.13 warns for a day-of-month format without a year in `datetime.strptime`. Avoid locale-specific parsing unless locale is part of the contract.

**Run — E05.**

```python
from datetime import date, time, datetime, timezone

print(date.fromisoformat("2025-01-02"))
print(time.fromisoformat("09:05:07"))
parsed = datetime.strptime("02/01/2025 09:05:07 +0530", "%d/%m/%Y %H:%M:%S %z")
print(parsed.isoformat())
print(parsed.strftime("%Y-%m-%d %H:%M:%S %z"))
print(parsed.astimezone(timezone.utc).isoformat())
print(datetime.fromisoformat("2025-01-01T00:00:00Z").isoformat())
print(datetime.fromisoformat("2025-01-01").tzinfo)
```

Expected:

```text
2025-01-02
09:05:07
2025-01-02T09:05:07+05:30
2025-01-02 09:05:07 +0530
2025-01-02T03:35:07+00:00
2025-01-01T00:00:00+00:00
None
```

Trace: `strptime` supplies fields according to the explicitly declared source pattern; `%z` provides an offset; `isoformat` emits a machine-friendly representation. A date-only ISO input accepted by `datetime.fromisoformat` is still not a valid event timestamp for our later contract.

## 8. Date and time arithmetic

A `timedelta` represents a fixed amount of time using days, seconds and microseconds. Its constructor accepts weeks, days, hours, minutes, seconds, milliseconds and microseconds. Floating arguments may be rounded to microseconds; choose integer units for exact representation. It has no month or year argument because calendar months and years have unequal lengths.

**Run — E06.**

```python
from datetime import date, datetime, timedelta, timezone

start = date(2024, 2, 28)
print(start + timedelta(days=1))
print(start + timedelta(days=2))
a = datetime(2025, 1, 1, 23, 45, tzinfo=timezone.utc)
b = a + timedelta(minutes=30)
print(b.isoformat())
print((b - a).total_seconds())
long_duration = timedelta(days=2, seconds=30)
print(long_duration.days, long_duration.seconds, long_duration.total_seconds())
negative = timedelta(seconds=-1)
print(negative.days, negative.seconds, negative.total_seconds())
```

Expected:

```text
2024-02-29
2024-03-01
2025-01-02T00:15:00+00:00
1800.0
2 30 172830.0
-1 86399 -1.0
```

`delta.seconds` is just the remainder after days, not the whole duration. Calculation: 2 × 86400 + 30 = 172830 seconds. `total_seconds()` returns a float and can lose microsecond accuracy for extremely long intervals. For date arithmetic, only whole `timedelta.days` affect a `date`; use `datetime` for subday calculations. `time` alone does not support adding a timedelta; combine it with a meaningful date first.

For a calendar schedule such as "the same local time tomorrow", work in the named zone and validate the result. For an exact elapsed interval between known instants, convert to UTC before adding or subtracting. For "one calendar month later", define what happens to the 31st when the next month has fewer days; do not substitute 30 days blindly. The detailed calendar recurrence engine is outside this lesson.

## 9. DST, ambiguous local times and gaps

Daylight saving time (DST) changes local clock offsets during the year in some places. Governments also change offsets for other reasons. When clocks move forward, some wall times are skipped (a **gap**); when clocks move backward, some wall times repeat (a **fold**). Shifts need not be one hour. A named zone is necessary to know the applicable rules.

### 9.1 Paper model: synthetic timezone

Assume a fictional zone uses +01:00 before a spring transition and +02:00 after it. At 01:00 UTC the local clock jumps from just before 02:00 to 03:00. Local 02:30 does not exist. Later the same zone changes back at 01:00 UTC: the local clock goes from just before 03:00 to 02:00. Local 02:30 occurs twice.

```text
Forward:  01:59:59 (+01) -> 03:00:00 (+02)
                         [02:00 ... 02:59 missing]
Backward: 02:59:59 (+02) -> 02:00:00 (+01)
          first 02:30        second 02:30
          UTC 00:30          UTC 01:30
```

This is a synthetic rule model, not an IANA key. The executable examples below use synthetic event times and a real historical IANA rule set to test actual library behavior.

### 9.2 A real repeated time: New York, 3 November 2024

**Run — E07.**

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

zone = ZoneInfo("America/New_York")
first = datetime(2024, 11, 3, 1, 30, tzinfo=zone, fold=0)
second = first.replace(fold=1)
for local in (first, second):
    print(local.isoformat(), local.astimezone(timezone.utc).isoformat(), local.fold)
print(first == second)
print((second - first).total_seconds())
print((second.astimezone(timezone.utc) - first.astimezone(timezone.utc)).total_seconds())
```

Expected:

```text
2024-11-03T01:30:00-04:00 2024-11-03T05:30:00+00:00 0
2024-11-03T01:30:00-05:00 2024-11-03T06:30:00+00:00 1
True
0.0
3600.0
```

This is not an error in the printout. With the same `tzinfo` object, datetime comparison and subtraction use wall fields and ignore `fold`. Equality across different zone objects also has special cases in repeated intervals. For instant equality, ordering, deduplication or elapsed differences, normalize valid aware values to UTC first. Never use local equality alone as a unique event identity.

`fold=0` chooses the earlier occurrence in a repeated interval; `fold=1` chooses the later. It is not a universal DST-on/off flag. The constructors do not verify whether a local reading is missing or ambiguous, and `fold=1` can be attached even when there is no fold. Do not assume assigning a `ZoneInfo` validates it.

### 9.3 A nonexistent local time: New York, 10 March 2024

**Run — E08.**

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

zone = ZoneInfo("America/New_York")
wall = datetime(2024, 3, 10, 2, 30)
for fold in (0, 1):
    candidate = wall.replace(tzinfo=zone, fold=fold)
    utc_value = candidate.astimezone(timezone.utc)
    back = utc_value.astimezone(zone)
    print(fold, candidate.isoformat(), back.isoformat())
```

Expected:

```text
0 2024-03-10T02:30:00-05:00 2024-03-10T03:30:00-04:00
1 2024-03-10T02:30:00-04:00 2024-03-10T01:30:00-05:00
```

Neither candidate round-trips to 02:30. It is nonexistent. By contrast, a repeated local time round-trips through UTC to two different UTC instants. An ordinary local time may yield the same instant for both candidate fold values. The algorithm is: try both folds → convert to UTC → convert back → retain candidates whose naive wall fields match → deduplicate UTC candidates → count 0, 1 or 2.

### 9.4 Classify and resolve a documented local source

**Run — E09.** This compact reference demonstrates the algorithm for valid `ZoneInfo` rules and representable dates, not a universal arbitrary `tzinfo` validator. It only accepts a naive `datetime` with `tzinfo=None`; a named zone is supplied by the trusted source contract.

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo


def local_candidates(wall, zone):
    if not isinstance(wall, datetime) or wall.tzinfo is not None:
        raise ValueError("expected naive wall datetime")
    if not isinstance(zone, ZoneInfo):
        raise TypeError("expected a named ZoneInfo zone")
    candidates = set()
    for fold in (0, 1):
        try:
            instant = wall.replace(tzinfo=zone, fold=fold).astimezone(timezone.utc)
            back = instant.astimezone(zone)
        except OverflowError as exc:
            raise ValueError("local timestamp outside supported range") from exc
        if back.replace(tzinfo=None) == wall:
            candidates.add(instant)
    return sorted(candidates)


def resolve_local(wall, zone, choice=None):
    if choice is not None and choice not in ("earlier", "later"):
        raise ValueError("invalid ambiguity policy")
    candidates = local_candidates(wall, zone)
    if len(candidates) == 0:
        raise ValueError("nonexistent local time")
    if len(candidates) == 1:
        return candidates[0]
    if choice is None:
        raise ValueError("ambiguous local time")
    return candidates[0] if choice == "earlier" else candidates[-1]


ny = ZoneInfo("America/New_York")
for wall in (datetime(2024, 3, 10, 2, 30), datetime(2024, 11, 3, 1, 30),
             datetime(2024, 11, 3, 3, 30)):
    print(wall.isoformat(), len(local_candidates(wall, ny)))
for choice in (None, "earlier", "later"):
    try:
        print(resolve_local(datetime(2024, 11, 3, 1, 30), ny, choice).isoformat())
    except ValueError as exc:
        print(str(exc))
try:
    resolve_local(datetime(2024, 3, 10, 2, 30), ny)
except ValueError as exc:
    print(str(exc))
```

Expected:

```text
2024-03-10T02:30:00 0
2024-11-03T01:30:00 2
2024-11-03T03:30:00 1
ambiguous local time
2024-11-03T05:30:00+00:00
2024-11-03T06:30:00+00:00
nonexistent local time
```

Walkthrough: the set contains UTC instants, not wall datetime objects (which could collapse folds). Round-tripping through UTC forces rule application. The naive wall comparison deliberately ignores `fold`; the UTC candidate retains the actual instant. The caller may explicitly choose earlier/later only if the business contract authorizes this. Otherwise reject and request an explicit offset. For a gap, reject by default; shifting to another clock reading is a distinct business policy that must be agreed and recorded, not silently done.

### 9.5 Wall arithmetic versus elapsed arithmetic

**Run — E10.**

```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

ny = ZoneInfo("America/New_York")
a = datetime(2024, 3, 9, 12, tzinfo=ny)
calendar_next = a + timedelta(days=1)
elapsed_next = (a.astimezone(timezone.utc) + timedelta(hours=24)).astimezone(ny)
print(calendar_next.isoformat())
print(elapsed_next.isoformat())
print((calendar_next - a).total_seconds() / 3600)
print((calendar_next.astimezone(timezone.utc) - a.astimezone(timezone.utc)).total_seconds() / 3600)
```

Expected: `2024-03-10T12:00:00-04:00`, `2024-03-10T13:00:00-04:00`, `24.0`, `23.0`, one per line. Same wall hour next day is not necessarily 24 elapsed hours. Calendar addition can even produce a nonexistent local time; validate before scheduling. At a fall transition the corresponding noon-to-noon interval can be 25 hours.

## 10. Unix timestamps and precision

The Unix/POSIX epoch is 1970-01-01T00:00:00+00:00. POSIX-style timestamps count seconds on a timeline that does not count leap seconds as separate seconds. Negative timestamps represent dates before the epoch. Date-time fields are limited to Python's calendar range, and some OS timestamp conversion functions have narrower supported ranges (historically 32-bit time systems can have a 2038 limit).

| Unit | Units per second | Example for one second after epoch |
|---|---:|---:|
| s | 1 | 1 |
| ms | 1,000 | 1000 |
| µs | 1,000,000 | 1000000 |
| ns | 1,000,000,000 | 1000000000 |

Never infer units just from magnitude or string length; declare them in schema names (`event_epoch_ms`, `mtime_ns`). `dt.timestamp()` returns floating seconds. `datetime.fromtimestamp(seconds, tz=timezone.utc)` reconstructs an aware UTC datetime; without `tz`, it returns naive local time. `time.time()` is wall-clock seconds; `time.time_ns()` returns integer nanoseconds, but units alone do not prove clock precision or accuracy. See lesson 05 for duration measurement.

### 10.1 Worked epoch conversion

**Run — E11.**

```python
from datetime import datetime, timezone, timedelta

zero = datetime(1970, 1, 1, tzinfo=timezone.utc)
print(zero.timestamp())
print(datetime.fromtimestamp(-1, tz=timezone.utc).isoformat())
instant = datetime.fromisoformat("2025-01-01T05:30:00+05:30")
print(instant.timestamp())
print(datetime.fromtimestamp(1735689600, tz=timezone.utc).isoformat())
print((zero + timedelta(milliseconds=1500)).isoformat())
```

Expected:

```text
0.0
1969-12-31T23:59:59+00:00
1735689600.0
2025-01-01T00:00:00+00:00
1970-01-01T00:00:01.500000+00:00
```

Independent calculation: from 1970 through 2024 there are 55 ordinary year lengths of 365 days plus 14 leap days = 20,089 days. 20,089 × 86,400 = 1,735,689,600 seconds. 05:30 at +05:30 converts to the same UTC midnight. For millisecond value 1500: quotient 1 second, remainder 500 ms = 500,000 µs.

### 10.2 Exact integer microseconds and nanosecond loss policy

Python `datetime` represents microseconds, not nanoseconds. A float timestamp cannot represent all microseconds across the entire datetime range; precision varies with magnitude. For exact integer epoch microseconds, subtract the aware UTC epoch and use the integer timedelta fields. No float multiplication is needed.

**Run — E12.**

```python
from datetime import datetime, timedelta, timezone

EPOCH = datetime(1970, 1, 1, tzinfo=timezone.utc)


def to_epoch_us(value):
    if not isinstance(value, datetime):
        raise TypeError("expected datetime")
    if value.tzinfo is None or value.utcoffset() is None:
        raise ValueError("offset required")
    try:
        delta = value.astimezone(timezone.utc) - EPOCH
    except OverflowError as exc:
        raise ValueError("timestamp out of range") from exc
    return (delta.days * 86400 + delta.seconds) * 1_000_000 + delta.microseconds


def from_epoch_us(value):
    if type(value) is not int:  # reject bool as well
        raise TypeError("integer microseconds required")
    try:
        return EPOCH + timedelta(microseconds=value)
    except OverflowError as exc:
        raise ValueError("timestamp out of range") from exc


for number in (-1, 0, 1, 1_735_689_600_123_456):
    value = from_epoch_us(number)
    print(value.isoformat(), to_epoch_us(value))
ns = -1
us, remainder_ns = divmod(ns, 1000)
print(us, remainder_ns)
print(from_epoch_us(us).isoformat())
```

Expected:

```text
1969-12-31T23:59:59.999999+00:00 -1
1970-01-01T00:00:00+00:00 0
1970-01-01T00:00:00.000001+00:00 1
2025-01-01T00:00:00.123456+00:00 1735689600123456
-1 999
1969-12-31T23:59:59.999999+00:00
```

The last two lines demonstrate flooring negative nanoseconds: −1 = (−1 × 1000) + 999. Choose a policy: reject nanosecond values that are not exactly representable, or retain integer nanoseconds separately and derive a lower-precision display with a documented floor or rounding rule. Do not silently discard the remainder. `to_epoch_us` assumes the supplied aware instant is semantically valid; validate named-zone wall input first as in section 9.

### 10.3 Resolution, precision and accuracy

- Representation granularity: the smallest increment the data type represents (datetime: 1 µs).
- Clock resolution: how finely the physical/software clock can actually change readings.
- Accuracy: how close a reading is to the intended reference time.
- Formatting precision: how many components or fraction digits you emit.

More decimal places do not guarantee an accurate clock. Two events may share one timestamp; use an event ID or sequence field for a deterministic tie-breaker. `isoformat(timespec="milliseconds")` truncates fractional seconds, not rounds.

**Run — E13.**

```python
from datetime import datetime, timezone

value = datetime(2025, 1, 1, 0, 0, 0, 987654, tzinfo=timezone.utc)
print(value.isoformat(timespec="microseconds"))
print(value.isoformat(timespec="milliseconds"))
print(value.isoformat(timespec="seconds"))
```

Expected: `2025-01-01T00:00:00.987654+00:00`, `2025-01-01T00:00:00.987+00:00`, `2025-01-01T00:00:00+00:00` on separate lines.

## 11. Interoperability and engineering architecture

In a distributed application, normalize events at the boundary, not at every downstream consumer.

```text
External timestamp + source contract
              |
        type / length / format / range validation
              |
        parse to aware datetime
              |
        resolve known local-zone ambiguity if needed
              |
        convert to UTC -> typed event -> sort / store / filter
              |
        format for transport (explicit precision + offset)
              |
        local-zone conversion for user/business display

Invalid input -> explicit rejection or counted quarantine
```

For a timestamp that denotes an occurred instant, choose UTC-aware datetimes internally and a documented serialization at boundaries. JSON does not natively serialize datetime objects via default `json.dumps`; convert explicitly to a string or declared integer unit. If the original offset, zone name or wall time matters, preserve those fields independently according to privacy and retention policy. For future appointments, keep the local schedule, named zone and ambiguity policy because a government can alter future timezone rules. A UTC value computed once may not satisfy future wall-time intent.

| Representation | Strength | Trade-off |
|---|---|---|
| UTC ISO text with fixed six fraction digits | Readable and portable; same canonical shape sorts lexically within Python's four-digit year range | Larger than integer; source zone not retained |
| Integer epoch microseconds | Exact within contract, compact, easy comparisons | Unit and range must be agreed |
| Integer epoch nanoseconds | Retains source precision | Python datetime loses submicroseconds; JavaScript numbers may lose integer precision |
| Local wall time + IANA key + ambiguity policy | Preserves intended local schedule | Requires timezone data and validation |

Never sort mixed-offset raw text to infer chronological order. Lexical order works only after consistent normalization, precision and format. Avoid transmitting large integer nanoseconds as JSON numbers to consumers that cannot safely represent them; agree on a decimal string or a suitable integer representation. A JavaScript `Number` exactly represents consecutive integers only through 2^53 − 1. Agree whether a leap-second representation, more than six fraction digits, or an unknown-offset convention is supported; our guided profile intentionally rejects unsupported forms rather than silently losing data. It is not a universal ISO/RFC validator.

Use half-open ranges `[start, end)` for event windows so adjacent windows do not double-count events at their boundary. Convert business-day boundaries in the named business zone to UTC, not by treating midnight UTC as local midnight. Clock synchronization and causal ordering across machines require other mechanisms; UTC normalization alone does not guarantee clocks agree or prove one event caused another.

## 12. Guided practical coding — strict UTC event normalizer

**Exercise G01 · Intermediate · associated lesson: 14.01.** Purpose: implement a small, deterministic ingestion boundary for log events. Prerequisites: sections 3–11, functions, lists, dictionaries, sorting, exceptions and basic tests. Use Python 3.13, `datetime`, `re`, `json` and `unittest` only; no named-zone data is needed in the core parser. `re.fullmatch` checks whether the entire string matches a pattern; `[0-9]` means ASCII digit, `{2}` exactly two, `?` optional, `|` alternatives. Advanced regex is deferred to Module 15.

### 12.1 Requirements and data contract

Accept a list of at most 100 synthetic records. Each record has exactly `event_id` (nonempty string, at most 32 characters) and `occurred_at` (string, at most 40 characters). IDs must be unique. For the exercise use synthetic IDs only. The accepted timestamp profile is `YYYY-MM-DDTHH:MM:SS[.ffffff](Z|±HH:MM)` where the fraction is optional and has 1–6 digits if present. Offset hours 00–23 and minutes 00–59; reject `-00:00` by policy to avoid conflating source conventions. Reject leap seconds, invalid calendar fields, absent offsets, date-only values, spaces, alternate ISO separators, excessive precision and out-of-range UTC conversion. Do not infer a timezone. Inputs are already materialized and bounded before processing; this is not a general-purpose streaming parser.

Output: new list of dictionaries with `event_id`, `occurred_at_utc`; canonical UTC six-digit fractional strings ending in `+00:00`. Sort by UTC datetime then ID; preserve input objects unchanged. On any invalid record fail the entire batch with `ValueError` containing a safe record position, not raw values. Wrong batch/container type also fails with `ValueError` by the exercise's single domain-error contract. No partial output. Runtime failure not explained by expected validation should propagate. Example:

| ID | Source time | Expected UTC |
|---|---|---|
| A | 2025-01-01T05:30:00+05:30 | 2025-01-01T00:00:00.000000+00:00 |
| B | 2024-12-31T19:00:00-05:00 | 2025-01-01T00:00:00.000000+00:00 |
| C | 2025-01-01T00:00:01Z | 2025-01-01T00:00:01.000000+00:00 |

### 12.2 Decompose before coding

1. Check type and length before parsing. Check the exact grammar and offset bounds, then let datetime validate real calendar fields.
2. Convert to UTC, translate expected parsing/range failures to safe errors, preserve cause for private diagnosis.
3. Validate each record and detect duplicate IDs using a set. Store typed sort keys separately from display text.
4. Sort only after all validation succeeds. Format and return new dictionaries.
5. Test normal, boundary and negative cases. Verify input has not changed, including after failure.

### 12.3 Guided implementation

**Run — G01a.** Save as `time_normalizer.py` in the scratch directory. This is reference code for guided practice; do not use it as an independent assessment submission. The regex uses raw strings (`r"..."`) to avoid Python string escape interpretation and is fixed and bounded.

```python
import json
import re
from datetime import datetime, timezone

STAMP = re.compile(
    r"[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}"
    r"(?:\.[0-9]{1,6})?(?:Z|[+-](?:[01][0-9]|2[0-3]):[0-5][0-9])"
)


def parse_event_time(raw):
    """Return a UTC-aware datetime for the lesson's strict text profile."""
    if not isinstance(raw, str) or not 1 <= len(raw) <= 40:
        raise ValueError("timestamp must be a bounded string")
    if STAMP.fullmatch(raw) is None or raw.endswith("-00:00"):
        raise ValueError("timestamp format or offset not supported")
    try:
        value = datetime.fromisoformat(raw)
        if value.tzinfo is None or value.utcoffset() is None:
            raise ValueError("offset required")
        return value.astimezone(timezone.utc)
    except (ValueError, OverflowError) as exc:
        raise ValueError("invalid timestamp") from exc


def normalize_events(records):
    if not isinstance(records, list) or len(records) > 100:
        raise ValueError("expected at most 100 records in a list")
    seen = set()
    typed = []
    for index, record in enumerate(records, start=1):
        try:
            if (not isinstance(record, dict) or len(record) != 2
                    or set(record) != {"event_id", "occurred_at"}):
                raise ValueError("invalid record fields")
            event_id = record["event_id"]
            if not isinstance(event_id, str) or not 1 <= len(event_id) <= 32:
                raise ValueError("invalid event identifier")
            if event_id in seen:
                raise ValueError("duplicate event identifier")
            instant = parse_event_time(record["occurred_at"])
        except ValueError as exc:
            raise ValueError(f"invalid event at position {index}") from exc
        seen.add(event_id)
        typed.append((instant, event_id))
    typed.sort()
    return [
        {"event_id": event_id, "occurred_at_utc": instant.isoformat(timespec="microseconds")}
        for instant, event_id in typed
    ]


if __name__ == "__main__":
    events = [
        {"event_id": "C", "occurred_at": "2025-01-01T00:00:01Z"},
        {"event_id": "B", "occurred_at": "2024-12-31T19:00:00-05:00"},
        {"event_id": "A", "occurred_at": "2025-01-01T05:30:00+05:30"},
    ]
    print(json.dumps(normalize_events(events), indent=2))
```

Run `python time_normalizer.py`. Expected output:

```json
[
  {
    "event_id": "A",
    "occurred_at_utc": "2025-01-01T00:00:00.000000+00:00"
  },
  {
    "event_id": "B",
    "occurred_at_utc": "2025-01-01T00:00:00.000000+00:00"
  },
  {
    "event_id": "C",
    "occurred_at_utc": "2025-01-01T00:00:01.000000+00:00"
  }
]
```

Trace in input order:

| Iteration | `event_id` | UTC instant | `seen` after append (unordered set) |
|---:|---|---|---|
| 1 | C | 00:00:01 | C |
| 2 | B | 00:00:00 | B, C |
| 3 | A | 00:00:00 | A, B, C |

Tuple sorting compares instant first; when equal it compares ID. A and B are separate events with identical instants; a timestamp is not a unique key. The function returns a new list; the caller owns whether and how to publish it. The script prints only after success. If used with real untrusted inputs in a later project, sanitize exception reporting at the external boundary: chained exceptions may contain raw text; keep detailed tracebacks private, never expose them in public responses. Real record size must be bounded before JSON decoding, not merely after parsing.

### 12.4 Automated regression tests

**Run — G01b.** Save as `test_time_normalizer.py` beside the previous scratch script. `unittest.TestCase` is a standard-library test container; each method starting `test_` is discovered. `assertEqual` compares expected with observed; `assertRaises` checks the specified exception. These are tests, not production input-validation assertions. `subTest` identifies each fixture if a looped case fails.

```python
import copy
import unittest
from datetime import datetime, timezone
from time_normalizer import parse_event_time, normalize_events


class TimeTests(unittest.TestCase):
    def test_same_instant(self):
        expected = datetime(2025, 1, 1, tzinfo=timezone.utc)
        for raw in ("2025-01-01T05:30:00+05:30", "2024-12-31T19:00:00-05:00",
                    "2025-01-01T00:00:00Z"):
            with self.subTest(raw=raw):
                self.assertEqual(parse_event_time(raw), expected)
                self.assertIs(parse_event_time(raw).tzinfo, timezone.utc)

    def test_fraction_and_leap_day(self):
        self.assertEqual(parse_event_time("2024-02-29T00:00:00.123456Z").microsecond, 123456)
        self.assertEqual(parse_event_time("2025-01-01T00:00:00.1Z").microsecond, 100000)

    def test_invalid_inputs(self):
        invalid = [None, 42, "", "x" * 41, "2025-01-01", "2025-01-01T00:00:00",
                   "2025-02-29T00:00:00Z", "2025-01-01T00:00:60Z",
                   "2025-01-01T24:00:00Z", "2025-01-01T00:00:00+05:60",
                   "2025-01-01T00:00:00+24:00", "2025-01-01T00:00:00-00:00",
                   "2025-01-01T00:00:00.1234567Z", "2025-01-01 00:00:00Z",
                   "2025-01-01T00:00:00Z\n", "0001-01-01T00:00:00+01:00",
                   "9999-12-31T23:59:59-01:00"]
        for raw in invalid:
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_event_time(raw)

    def test_sort_ties_and_no_mutation(self):
        events = [
            {"event_id": "C", "occurred_at": "2025-01-01T00:00:01Z"},
            {"event_id": "B", "occurred_at": "2024-12-31T19:00:00-05:00"},
            {"event_id": "A", "occurred_at": "2025-01-01T05:30:00+05:30"},
        ]
        original = copy.deepcopy(events)
        result = normalize_events(events)
        self.assertEqual(result, [
            {"event_id": "A", "occurred_at_utc": "2025-01-01T00:00:00.000000+00:00"},
            {"event_id": "B", "occurred_at_utc": "2025-01-01T00:00:00.000000+00:00"},
            {"event_id": "C", "occurred_at_utc": "2025-01-01T00:00:01.000000+00:00"},
        ])
        self.assertEqual(events, original)

    def test_empty_and_max_batch(self):
        self.assertEqual(normalize_events([]), [])
        records = [{"event_id": str(i), "occurred_at": "2025-01-01T00:00:00Z"}
                   for i in range(100)]
        self.assertEqual(len(normalize_events(records)), 100)
        with self.assertRaises(ValueError):
            normalize_events(records + [records[0]])

    def test_bad_record_and_duplicate(self):
        good = {"event_id": "a", "occurred_at": "2025-01-01T00:00:00Z"}
        for bad in ({}, None, good, {**good, "extra": 1},
                    {"event_id": "", "occurred_at": good["occurred_at"]},
                    {"event_id": "x", "occurred_at": "2025-01-01T00:00:00"}):
            events = [good, bad]
            original = copy.deepcopy(events)
            with self.subTest(bad=bad):
                with self.assertRaisesRegex(ValueError, "position 2"):
                    normalize_events(events)
                self.assertEqual(events, original)

    def test_lexical_order_trap(self):
        events = [
            {"event_id": "later", "occurred_at": "2024-12-31T23:30:00-02:00"},
            {"event_id": "earlier", "occurred_at": "2025-01-01T05:30:00+05:30"},
        ]
        self.assertEqual([x["event_id"] for x in normalize_events(events)], ["earlier", "later"])


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_time_normalizer` and repeat with `python -O -m unittest -v test_time_normalizer`. Expect seven passing test methods; elapsed time is variable. Do not delete negative cases or change expected results merely to make tests green. `copy.deepcopy` is used here only to snapshot these tiny fixtures; its mechanisms belong to lesson 16.

### 12.5 Guided variation, debugging and acceptance

Add one record representing a UTC midnight crossing, predict its position, and rerun. Change an offset to an invalid minute value and confirm the batch raises rather than returning a partial list. Explain the error cause in a private trace. If sorting appears wrong, print typed UTC values from synthetic inputs rather than raw production data. If tests fail with `ModuleNotFoundError`, check the current scratch directory and module name.

Complexity for `n` bounded records, maximum field length `L`: validation/normalization is O(nL) for the fixed grammar and bounded strings, sorting is O(n log n) comparisons, and storage is O(nL) including IDs and output (O(n) if field lengths are treated as fixed). Python sorting may use additional O(n) auxiliary memory. This is not a claim of measured speed, and the cap does not constrain upstream allocation by a caller that has already loaded huge inputs. No external resources or handles are owned by the functions. Delete only your own scratch files after saving evidence; on failure correct the fixture/code and rerun rather than publishing partial results.

Acceptance: all seven methods pass in normal and optimized mode; three known UTC strings and order match; invalid record produces explicit rejection; no input mutation; one new independent edge-case test and an explanation of parse/convert/format boundaries. Deliver your script, test transcript, hand-worked UTC values, modified fixture and reasoning in your evidence workspace.

## 13. Independent coding and mini-project (no complete solutions)

Complete the following without copying the guided solution. Each is a separate scratch activity, not an addition to the official tree. Shared environment: Python 3.13, standard library only unless named-zone data is necessary; limits in section 2. Use synthetic data; no network or system clock changes. Each task requires a written contract, predicted results, runnable code, normal and negative tests, a failure explanation, and observed evidence. Stop on unexpected resource use or missing dependencies; remove only self-created scratch files after evidence capture. Hints are progressive; read the next hint only when stuck.

### I01 — Calendar and epoch utility (beginner → intermediate)

**Objective:** choose date versus datetime, use arithmetic, unit conversion and explicit validation. Prerequisites: sections 4, 7, 8, 10; functions and exceptions.

Design `calendar_report(raw_date, epoch_ms)` returning a dictionary with next calendar date and UTC datetime text at microsecond precision. `raw_date` must be exactly ASCII `YYYY-MM-DD`; `epoch_ms` must be an integer, not bool. Reject invalid input and out-of-range conversions with `ValueError` under your chosen domain contract. Use `date`, `datetime`, `timedelta`, `timezone`; optional simple regex. Avoid floats for epoch conversion.

| Case | Input | Expected |
|---|---|---|
| Normal | `2025-01-01`, `1500` | next `2025-01-02`; epoch `1970-01-01T00:00:01.500000+00:00` |
| Leap | `2024-02-28`, `-1` | next `2024-02-29`; epoch `1969-12-31T23:59:59.999000+00:00` |
| Boundary | `9999-12-31`, `0` | reject next-day overflow |
| Invalid | `2025-02-29`, `0`; valid date and `True`; `20250101`, `0` | reject each |

Decompose input shape, calendar parsing, range checking, integer arithmetic and output formatting. Hints: (1) date arithmetic needs one day, not an integer added directly; (2) epoch plus integer timedelta avoids platform timestamp range limitations but still has datetime bounds; (3) translate only expected errors. Dry-run the negative millisecond example. Debug off-by-one dates and boolean-as-int mistakes. With bounded input, constant-size operations; no owned resources. Acceptance: all table cases and two learner-chosen boundary cases pass, no timezone assumption and no float conversion. Submit test evidence and teach back why milliseconds are not seconds.

### I02 — Local appointment validator (advanced)

**Objective:** handle known local wall times and ambiguity policies. Prerequisites: section 9, basic set/list usage; working IANA data. Implement independently a function taking a naive local datetime, approved key (`America/New_York` or `Asia/Kolkata`) and optional earlier/later choice; output canonical UTC or a specific safe rejection. Unlike the guided resolver, your function must also return the original approved zone key and selected offset in an auditable result dictionary for successful conversions. Reject invalid types, unsupported keys/policies, missing times and repeated times without choice. The caller must provide the known source timezone; no unknown naive guessing.

| Fixture | Expected |
|---|---|
| New York 2024-11-03 01:30, no choice | ambiguous rejection |
| Same, earlier | 2024-11-03T05:30:00+00:00 (format may add `.000000`) |
| Same, later | 2024-11-03T06:30:00+00:00 |
| New York 2024-03-10 02:30 | gap rejection, even with a choice |
| Kolkata 2025-01-01 05:30 | 2025-01-01T00:00:00+00:00 |
| Already aware input or unknown key | explicit rejection |

First draw the synthetic transition from section 9.1; manually calculate both candidate offsets. Hints: (1) use a UTC round-trip, not only `utcoffset`; (2) deduplicate UTC values; (3) zero candidates means gap. Implement and trace independently; test ordinary, gap, fold, invalid choice and range boundary. A fixed number of conversions, bounded memory per call; no user-supplied file paths. If named data is missing, record blocked status, not a fake pass. Acceptance: table matches, successful result also includes the original zone key and chosen offset (e.g., `-04:00` for the earlier New York fold), explain why direct datetime comparison can collapse folds, record actual timezone database provenance or unknown and why. No full solution is provided here.

### I03 — Mini-project: event timeline and business-day report (integrated)

**Objective:** implement a local synthetic pipeline reusable in Module 14's file and time toolkit and later log/data-quality projects. Prerequisites: G01, I01 and named-zone conversion. Stack: `datetime`, `zoneinfo`, lists, dictionaries, sets, `unittest`; no external services, no database. Design an independent function taking at most 100 input records and an approved business zone (`Asia/Kolkata` or `America/New_York`). Record schema exactly `event_id`, `occurred_at` with the G01 field limits and strict timestamp profile. ID uniqueness is enforced among accepted records (first valid record wins); invalid earlier records do not reserve IDs. This differs deliberately from G01's fail-fast policy: malformed individual records are quarantined, whereas invalid batch type, size or business zone fails the entire call before processing. Quarantine contains only 1-based position and stable reason code, not raw values. Define and document deterministic reason precedence for records with multiple problems.

Required output: a dictionary containing `total`, `accepted`, `rejected`, chronological `events` (UTC canonical timestamp and ID), `daily_counts` (business-zone ISO date mapped to count), and `errors` (position and reason). The invariants are `total = accepted + rejected`, `sum(daily_counts.values()) = accepted`, and `len(errors) = rejected`. Sort accepted events by UTC then ID. Reject unrepresentable business-zone conversions rather than incrementing accepted counts. Do not use timestamp as a unique identity.

Synthetic fixture, given in input order:

| ID | occurred_at |
|---|---|
| c | 2025-01-01T00:30:00Z |
| a | 2025-01-01T00:15:00+05:30 |
| b | 2024-12-31T18:45:00Z |
| d | 2025-01-01T00:00:00 |
| a | 2025-01-01T00:00:00Z |

For Kolkata: total 5, accepted 3, rejected 2; accepted order a, b, c; daily counts `{"2025-01-01": 3}`; positions 4 and 5 rejected (missing offset, duplicate ID). For New York, all three accepted events belong to 2024-12-31. Manually derive these results before coding. Design a second fixture with one accepted instant just before and one at local midnight, plus a repeated-time case represented with explicit offsets. Also test empty input, max size, bad batch type, unknown zone, malformed record, invalid ID, duplicate after malformed first record, precision and output input immutability.

Implementation guidance: separate validation, normalization, local-date calculation, aggregation and report assembly. Hints: (1) normalize before sorting; (2) convert UTC to business timezone before `.date()`; (3) add to seen only after all record checks; (4) catch expected validation/range failures per record but let unexpected defects propagate. Dry-run counts at each iteration. If timezone-data lookup fails, stop instead of treating all data as invalid. Complexity: O(n log n) comparisons plus bounded parsing and conversion; O(n) records and O(k) distinct days in memory (k ≤ n). Not a streaming or production-scale implementation. Keep test fixtures tiny; no persistence required; if creating scratch files, use exclusive filenames or a private temp directory and close handles.

Deliverables: written contract, script, test suite, report from both zones, manual oracle, documented ambiguity/precision policy, dependency record and one code review. Acceptance: all invariants and known counts pass; no hidden skipped records, no raw timestamp in rejection reports, stable order, boundary tests, repeatable output for fixed fixtures and recorded timezone rules. Explain why an ML feature grouped by the wrong local date can affect training and monitoring. Do not consult a generated full solution before submission.

## 14. Debugging and common mistakes

| Symptom | Likely cause | Investigation / repair |
|---|---|---|
| `TypeError` comparing timestamps | Mixed naive and aware objects | Inspect `tzinfo` and `utcoffset`; reject unresolved naive values |
| Time shifted by 5:30 twice | Used `replace` or manually applied offset then converted | Trace source and normalized UTC; use `astimezone` once |
| 1970 or far future unexpected date | Wrong epoch unit | Check schema and hand-calculate quotient/remainder |
| `ValueError` on parse | Invalid calendar or mismatched contract | Check controlled fixture, expected format, leap day and offset bounds |
| `OverflowError` / `OSError` in timestamp conversions | Range or platform C-library limit | Check unit and range; handle expected failures; use aware epoch arithmetic if suitable |
| `ZoneInfoNotFoundError` | Missing data or invalid key | Confirm approved key; check timezone search/data source; don't silently guess |
| Same timestamp twice | Repeated wall time or limited clock resolution | Compare UTC plus ID; preserve explicit ambiguity policy |
| 24h result across DST instead of 23h | Wall arithmetic with same `tzinfo` | Convert both valid instants to UTC before subtracting |
| Date grouping differs by server | Host-local defaults | Explicit business timezone, fixed fixtures |
| Fraction shortened | Output timespec or float conversion | Inspect unit and policy, retain integer source precision if required |
| Reproducibility differs across machines | Locale, timezone database, interpreter or source format differs | Record environment and rules, avoid implicit locale/zone |

Debug systematically: reproduce with one fixed synthetic timestamp → write expected instant by hand → inspect type and offset → isolate parse from convert from format → add regression test → correct smallest cause → rerun positive and negative tests. A successful parser can still have a logic bug; use a known-answer oracle. Do not hide failures with `except Exception: pass`, `assert`-only validation, or a guessed fallback.

## 15. Engineering applications and trade-offs

| Domain | Application | Correctness requirement |
|---|---|---|
| Software/backend | API events, booking times, expiry timestamps | Explicit source offset and schedule semantics |
| Data engineering | ETL event-time sorting, daily partitions | Normalize instants; define business zone and half-open windows |
| DevOps/SRE | Correlate logs from different regions | UTC event labels; clock skew is a separate problem |
| ML engineering | Time-based train/test splits and point-in-time features | No future-event leakage; distinct event and ingestion time |
| MLOps | Model run and artifact metadata | Stable UTC serialization and version provenance |
| GenAI/agent systems | Request traces, task deadlines, audit events | UTC for recorded events, monotonic time for execution duration |
| AI infrastructure | Inference logs and usage windows | Consistent timestamp units, no implied precision or clock agreement |

For a few records, Python's standard library is sufficient. Larger tabular pipelines may use pandas, Arrow or database timestamp types later; those tools have their own units, timezone semantics and ranges. Extra dependencies should solve a demonstrated problem. Retaining every raw field improves auditability but increases storage/privacy costs. Retain only what your contract and authorization require. These exercises are local learning utilities, not proof of production readiness, distributed consistency or security certification.

## 16. Knowledge assessment — attempt before consulting examples

Answer in your own words, without AI and without running code first. Then verify by writing a minimal test where appropriate.

1. Distinguish a date, wall time, UTC instant and duration. Why does an event need more information than a date?
2. Is an object with non-None `tzinfo` always aware and semantically valid? Explain both parts.
3. Convert `2025-01-01T00:15:00+05:30` to UTC by hand. What is the resulting calendar date?
4. Compare `replace(tzinfo=timezone.utc)` with `astimezone(timezone.utc)` for an offset-bearing value.
5. Why can the same named zone have two offsets within a year? Why is `IST` insufficient as a source contract?
6. Explain a fold and a gap; draw both and state how the candidate round-trip detects them.
7. Explain why two repeated local times using the same timezone object can compare equal despite different instants.
8. Explain the difference between `timedelta.seconds` and `.total_seconds()` for negative durations.
9. Convert 1,735,689,600 Unix seconds to integer milliseconds and microseconds. Why can you not infer a timestamp's unit from digit count alone?
10. What is lost when microseconds are formatted as milliseconds? What is a nanosecond-returning clock's actual accuracy?
11. Why does `fromisoformat` accepting a string not prove it meets a protocol schema?
12. Why is sorting raw offset-bearing strings unsafe? What is a deterministic tie-breaker?
13. Which clock would you use to timestamp an inference event and which to measure its runtime? Explain the distinction without benchmarking.
14. What must be recorded to reproduce named-zone conversion? What happens if the rules are updated?
15. Review the hypothetical bug `datetime.fromisoformat(raw).replace(tzinfo=timezone.utc)`: write a failing test before fixing it.
16. Design tests for a gap, fold, malformed offset, leap day, negative epoch, high precision, range overflow and same-instant duplicate timestamp.

Do not treat a correct verbal explanation as sufficient practical evidence. Review relevant sections after attempting; keep the independent assessment answers separate for mentor review.

## 17. Mastery gate and independent AI verification

This is a proposed lesson-level checklist; the actual stage/module gate takes precedence. File design quality does not establish your learning completion.

| Mandatory competency | Required evidence |
|---|---|
| Explain date/time types and aware/naive values | Teach-back answers 1–5; manual UTC crossing |
| Correct arithmetic, epoch units and precision | E06/E11/E12 predictions and I01 tests |
| Named-zone gap/fold behavior | E07–E10 and I02 observed results, timezone data record |
| Strict validation and canonical UTC sorting | G01 run plus seven test methods in normal and optimized mode, independent variation |
| Independent data-processing competence | I03 report and tests including rejected records and local-day boundary |
| Debugging and AI independence | Identify and fix incorrect `replace` conversion; retain failing then passing regression |
| Evidence integrity | Record expected vs actual, commands, versions, dependencies, limits and failures |

If AI was used for exploration, keep its changes small and inspect the diff yourself. Check that it did not remove negative tests, change the oracle, mock all timezone operations, or replace explicit offset validation with a permissive parser. Independently implement I01–I03 without AI; explain each function, trace each branch, and create a new test case not supplied to the AI. Reproduce one deliberately introduced bug, fix it and rerun. A generated explanation or green test suite alone is not mastery.

Use a record like this in your working notes (fill actual results yourself):

| Evidence field | Learner entry |
|---|---|
| Lesson revision / date | pending |
| Python version, executable, OS | pending |
| Zone data source, release, keys, search path | pending |
| Script/test commands and fixture version | pending |
| Expected output and independent calculation | pending |
| Actual output, test counts, exit status | pending |
| Failure reproduction, corrective change and rerun | pending |
| AI assistance disclosed / independent defense | pending |
| Remaining limitations and remediation | pending |
| Gate outcome | not started / in progress / blocked / passed with evidence |

Passing requires every mandatory competency with observed evidence, not an average score. If missing IANA data blocks named-zone tasks, finish fixed-offset work and mark the gate blocked until those tasks can be run. Revisit the corresponding section, rerun failed cases and regressions, then explain without AI. Review after one day and one week with new inputs.

## 18. Curriculum handoff

You now have the conceptual and practical foundation to work with event timestamps and calendar operations. These capabilities are reused in [01-standard-library-file-and-time-toolkit.md](../Projects/01-standard-library-file-and-time-toolkit.md) (file metadata UTC conversion and manifest), the log investigation and streaming log projects, and data-quality preprocessing. The following scheduled topic is [04-math-decimal-fractions-and-numerical-utilities.md](04-math-decimal-fractions-and-numerical-utilities.md). Detailed clock measurement belongs to lesson 05; statistical tools to lesson 13; filesystem metadata and portability to lesson 17; database timestamp persistence, distributed system clocks and ML feature-store architecture are later responsibilities. Do not proceed merely because this document has been read; verify the prerequisite and lesson evidence first.
