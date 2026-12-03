# datetime.sdr (`sidra-lang/datetime.sdr`)

Pure-Sidra UTC `DateTime`, `Duration`, proleptic Gregorian calendar arithmetic, and ISO-8601 / RFC-3339 parsing & formatting.

## Features

- **`Duration`**: signed millisecond `Int64` durations (`durationFromMillis`, `durationFromSecs`, `durationFromMinutes`, `durationFromHours`, `durationFromDays`, `durationAdd`, `durationSub`, `durationNeg`, `durationAbs`, `durationScale`, `durationCompare`)
- **`DateTime`**: normalized UTC civil date & time (`dateTimeUtc`, `dateUtc`, `nowUtc`, `fromUnixSeconds`, `fromUnixMillis`, `toUnixSeconds`, `toUnixMillis`, `addDuration`, `subDuration`, `diffDateTime`, `addDays`, `addSeconds`, `compareDateTime`)
- **Calendar queries**: O(1) Howard Hinnant civil-days algorithms supporting pre-1970 and far-future dates (`isLeapYear`, `daysInMonth`, `dayOfWeek`, `isoWeekday`, `dayOfYear`)
- **ISO-8601 / RFC-3339**: `parseRfc3339` (with `Z` and `+HH:MM`/`-HH:MM`/`+HHMM`/`-HHMM` timezone offset normalization to UTC), `parseIsoDate`, `formatRfc3339`, `formatRfc3339Millis`, `formatIsoDate`, `formatIsoTime`

## Usage

Add to your `sidra.toml`:

```toml
[deps]
datetime = { git = "github.com/sidra-lang/datetime.sdr", version = "0.1.0" }
```

```sidra
use datetime.{parseRfc3339, formatRfc3339, addDays, durationFromHours, addDuration}
use std.result.{Ok, Err}

def main(): Void = match parseRfc3339("2026-11-27T23:22:26+08:00") {
    Ok(dt) -> printLn(formatRfc3339(addDuration(addDays(dt, 1), durationFromHours(intToI64(2))))),
    Err(e) -> printLn("error: " + e),
}
```

## Development

```sh
sidra check
sidra doc datetime
sidra test
```
