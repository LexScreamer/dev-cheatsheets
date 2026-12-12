# Unix timestamps and ISO 8601

## The core

Unix time = **seconds** since 1970-01-01 00:00:00 **UTC**, ignoring leap seconds.

```
1733961600 → 2024-12-12T00:00:00Z
```

## Seconds vs milliseconds

| System | Unit | Example for 2024-12-12 00:00 UTC |
|---|---|---|
| Unix / most languages | seconds | `1733961600` |
| JavaScript `Date.now()`, Java | **milliseconds** | `1733961600000` |

A 10-digit value is seconds, a 13-digit value is milliseconds. Mixing them shifts dates by ~52 000 years — check the digit count before parsing.

## Negative and future values

- Negative timestamps = dates before 1970 (`-86400` = 1969-01-01). Legal in most languages.
- **32-bit signed integers overflow on 2038-01-19** — any system still storing seconds in `int32` will break. Use 64-bit.

## ISO 8601: the exchange format

```
2024-12-12T00:00:00Z                       Z means UTC
2024-12-12T03:00:00+03:00                  explicit offset — same instant
2024-12-12T03:00:00+03:00[Europe/Moscow]   offset + named zone
```

- `Z` and `+00:00` mean the same instant.
- **An offset is not a timezone**: `+03:00` is just a number of hours; `Europe/Moscow` carries DST history and rules.
- Store and transmit **UTC in ISO 8601**; convert to local time only for display.

## Quick conversions

```bash
date -u +%s                          # now, seconds (Linux/macOS)
date -u -d @1733961600               # seconds → date
date -u -j -f "%s" 1733961600        # macOS variant
```

```javascript
Date.now()                            // ms
new Date(1733961600000).toISOString() // "2024-12-12T00:00:00.000Z"
```
