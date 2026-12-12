# Cron expressions

## Syntax

```
* * * * *
| | | | |
| | | | +-- day of week  (0-7 or SUN-SAT; 7 = Sunday)
| | | +---- month        (1-12 or JAN-DEC)
| | +------ day of month (1-31)
| +-------- hour         (0-23)
+---------- minute       (0-59)
```

## Common schedules

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour, on the hour |
| `0 9 * * *` | Daily at 09:00 |
| `0 9 * * 1-5` | Weekdays at 09:00 |
| `30 8 1 * *` | 1st of the month at 08:30 |
| `0 0 * * 0` | Sundays at midnight |
| `0 0 1 1 *` | New Year's midnight |
| `0 */6 * * *` | Every 6 hours |
| `0 9,18 * * *` | At 09:00 and 18:00 |
| `0 9-17 * * *` | Hourly, 09:00–17:00 |
| `0 9 1-7 * 1` | First Mon–Fri of the month at 09:00 |
| `@daily` / `@hourly` / `@weekly` / `@monthly` / `@reboot` | Shorthand forms |

## Traps

- **`*/N` in the day-of-month field is not "every Nth day"** — it means days 1, N+1, 2N+1… of every month, which shifts constantly. Classic cron has no native "every 3rd day"; chain it with an external counter or use systemd timers.
- **Both day fields set = OR, not AND.** `0 0 13 * 5` fires on the 13th *and* every Friday — not "13th if it's a Friday".
- **Cron uses the server timezone.** A `0 9 * * *` on a UTC box runs at 12:00 Moscow time. Check `timedatectl` / `date` before blaming the schedule.
- **`%` must be escaped** in the command part (`\%`) — cron treats a bare `%` as a newline and truncates the command.
- **The environment is minimal**: no user PATH, no shell profile. Use absolute paths (`/usr/bin/curl`) or set `PATH=` inside the crontab.
- **Missed runs while the machine was off are not replayed** (except `@reboot` and anacron setups). For critical jobs, keep your own "last success" timestamp and check it at start.
