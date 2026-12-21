---
title: Working with time
description: Rules for storing, exchanging, showing and editing dates, times and durations in OpenRemote, each with its reasoning.
---

# Working with time

These guidelines apply to all code that stores, exchanges, shows or edits dates, times and durations, in the backend, the UI or any other API that involves temporal values.
Each rule describes the reasoning behind it, informing reviewers how to make the code adhere.

## Principles

1. **Know the kind of value.**
   An [instant, a clock time, a duration and a calendar period](#terms) each have their own rules.
2. **Instants are in UTC.**
   Store and exchange [instants](#instants) in UTC, and convert them to a time zone only where a person reads or enters a time.
3. **Clock times keep their time zone.**
   Store a clock time, such as the start of a simulator run, with its [time zone](#time-zones), as it means a time on a clock rather than one moment.
4. **Time zones are names, not offsets.**
   Store `Europe/Amsterdam`, never `+01:00`, as an offset is right for one moment only.
5. **A day is not 24 hours.**
   Treat days, weeks, months and years as [calendar periods](#durations-and-calendar-periods), as a day is longer or shorter by the [offset change](#terms) of its time zone, such as a DST change.
6. **Libraries do the date math.**
   Leave parsing, formatting and date math to `java.time`, `Intl` and other libraries or APIs, rather than to string handling or fixed numbers of milliseconds.
7. **Ranges are half-open.**
   A [range](#ranges) includes its start and excludes its end, written `[start, end)`.
8. **Users see their own time zone.**
   [Show times](#showing-dates-and-times) in the user's time zone, and label any other.
9. **The server's time zone carries no meaning.**
   Never let the [server's time zone](#storage) decide what a value means, as it can be set to anything.

The sections below describe each principle in detail, with its reasoning.

## Terms

| Term            | Meaning                                                                                        | Example                                                     |
| --------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Instant         | A point in time that is the same everywhere                                                    | The moment a value was measured                             |
| Clock time      | A date and time on the clock of a time zone                                                    | The start of a simulator run at 08:00 in `Europe/Amsterdam` |
| Duration        | Elapsed time, a fixed number of milliseconds                                                   | A rule condition that holds for `PT1H`                      |
| Calendar period | Days, weeks, months or years, whose length depends on the calendar                             | One month of history in a chart                             |
| Time zone       | The rules of a region's clock for every date, named in the IANA time zone database             | `Europe/Amsterdam`                                          |
| Offset          | The difference between a clock and UTC at one moment                                           | `+01:00` in Amsterdam in winter, `+02:00` in summer         |
| Offset change   | A moment at which a time zone moves its clocks, for DST or because its standard offset changes | 29 March and 25 October 2026 in `Europe/Amsterdam`, for DST |
| Gap             | The clock time an offset change skips, which never happens                                     | 02:00 to 03:00 on 29 March 2026 in `Europe/Amsterdam`       |
| Overlap         | The clock time an offset change repeats, which happens twice                                   | 02:00 to 03:00 on 25 October 2026 in `Europe/Amsterdam`     |

## Instants

- Store and exchange instants in UTC.
- As a string, write an instant in RFC 3339 in UTC with a `Z` suffix, such as `2026-12-02T09:11:00.000Z`.
  Never send a date and time without an offset.
- As a number, an instant is epoch milliseconds, never seconds.
  Never guess the unit from the size of the number.
- Precision below a millisecond needs a string or a field of its own.
- Accept a string with another offset, such as `2026-12-02T10:11:00+01:00`, on input.
  Parse it with a date library into the instant it names, and send it back out in UTC with `Z`.
- Use epoch numbers only for instants.
  Dates, clock times and schedules keep formats of their own.
- A `timestampISO8601` attribute value is returned as it was written, including an offset such as `+01:00`.
  It is the client's own value, and the rules above cover what OpenRemote produces itself.

**Why:** a date and time without an offset names a different instant for every reader.
One unit for numbers means a reader never has to guess, and epoch milliseconds is what `Instant` and `Date` fields already send.

## Time zones

- Store a time zone as an IANA name, such as `Europe/Amsterdam`, never as an offset such as `+01:00` or an abbreviation such as `CET`.
- Resolve a clock time with its time zone on its own date, never with an offset taken at another moment, such as today's.
- Store a clock time together with its time zone, as the simulator does with the `timezone` of its agent link.

**Why:** an offset is right for one moment and a time zone for every date.
`+01:00` is Amsterdam in winter only, so a date in summer converted with it is an hour off.
A clock time without its time zone cannot be turned back into an instant.

## Durations and calendar periods

- Minutes and hours are elapsed time, a fixed number of milliseconds.
- Days, weeks, months and years are calendar periods.
  Add them with `moment` or `java.time` in a time zone, never as a fixed number of milliseconds.
- Where a stored length can be either, use the value type that says which: `timeDurationISO8601` for elapsed time and `periodDurationISO8601` for a calendar period.
- The ISO 8601 lengths of rule conditions, gateway filters, notifications and forecasts follow the same rule: `PT1H` is an hour of elapsed time and `P1D` a calendar day.

**Why:** around an offset change for DST a day usually lasts 23 or 25 hours, but 23½ or 24½ in `Australia/Lord_Howe` and 22 or 26 in `Antarctica/Troll`.
A change of a time zone's standard offset can even skip a date, as `Pacific/Apia` skipped 30 December 2011.
A month lasts 28 to 31 days and a year 365 or 366 days.
`P1D` means 24 hours as a `timeDurationISO8601` and one calendar day as a `periodDurationISO8601`, so Saturday 28 March 2026 12:00 in Amsterdam plus `P1D` is Sunday 13:00 as the first and Sunday 12:00 as the second.

| Length                                                                                                | Kind            | On 29 March 2026 in `Europe/Amsterdam` |
| ----------------------------------------------------------------------------------------------------- | --------------- | -------------------------------------- |
| Chart window `24Hours`                                                                                | Elapsed time    | 24 hours                               |
| Chart window `Day`                                                                                    | Calendar period | 23 hours                               |
| Chart window `7Days`                                                                                  | Calendar period | 167 hours when it holds this day       |
| [Simulator replay offset](../../user-guide/040-agents-protocols/100-simulator.md#time-and-time-zones) | Elapsed time    | Seconds after the run starts           |
| Rule duration, such as `PT1H`                                                                         | Elapsed time    | 1 hour                                 |

### Time windows

A time window, such as the one a chart shows, is either a calendar window or a rolling window:

| Window          | Examples                                                        | `current`               | `last`                   | `next`                  |
| --------------- | --------------------------------------------------------------- | ----------------------- | ------------------------ | ----------------------- |
| Calendar window | `Hour`, `Day`, `Week`, `Month`, `Year`                          | The unit that holds now | The whole unit before it | The whole unit after it |
| Rolling window  | `60Minutes`, `24Hours`, `7Days`, `30Days`, `6Months`, `365Days` | Now in the middle       | Ends at now              | Starts at now           |

A calendar window is a calendar period in the user's time zone.
A rolling window is a length, so `24Hours` is elapsed time and `7Days` is seven calendar days, following the rule above.

**Why:** a rolling window is named after its length, so it follows the rule for durations and periods rather than a calendar.

## Clock times across a DST change

This applies wherever a clock time becomes an instant, such as the start of a simulator run, a recurrence, the time trigger of a rule, a chart window, a bucket, or a date and time typed into a picker.
At an offset change, such as the two DST changes a year, a clock time can be missing or happen twice, usually for an hour:

- **Gap:** the clocks jump forward, for DST in spring, and the time they jump over never happens.
  A time in the gap moves later by the length of the jump.
- **Overlap:** the clocks go back, for DST in autumn, and the time they go back over happens twice.
  A time in the overlap means the first of the two.

When and by how much depends on the time zone.
In `Europe/Amsterdam` the clocks jump from 02:00 to 03:00 on 29 March 2026, and go back from 03:00 to 02:00 on 25 October 2026.
In `America/Santiago` the jump is at midnight, so 00:00 itself does not happen on 6 September 2026.
In `Australia/Lord_Howe` the clocks move by 30 minutes, and in `Antarctica/Troll` by 2 hours.

For example, a simulator run scheduled every day at 02:30 in `Europe/Amsterdam`:

| Date            | Starts at                        | Reason                                                          |
| --------------- | -------------------------------- | --------------------------------------------------------------- |
| 29 March 2026   | 03:30 CEST, with its first value | 02:30 never happens, and 03:30 is still 2½ hours after midnight |
| 30 March 2026   | 02:30 CEST                       | A normal day                                                    |
| 25 October 2026 | 02:30 CEST, the first 02:30      | 02:30 happens twice                                             |

A run scheduled at 00:00 is not affected in `Europe/Amsterdam`, but it is in `America/Santiago`.

**Why:** RFC 5545 with its verified [Erratum 4271](https://www.rfc-editor.org/errata/eid4271), `java.time` and a JavaScript `Date` all resolve these times this way, so the backend, the UI and calendar apps agree.

## Ranges

- A range includes its start and excludes its end, written `[start, end)`.
  A day runs from 00:00 to 00:00 the next day.
- A label with dates only shows the last day it includes, such as "Nov 2, 2026" for a day or "Nov 1 – Nov 7" for a week.
- A label with a time shows the end as it is, such as "17:00 – 18:00".

**Why:** consecutive ranges then never share a moment, the length of a range is its end minus its start, and both hold across DST and at any precision.
An end such as 23:59:59.999 only works while every timestamp is stored to the millisecond.
A date label reads as whole days, so "Nov 2 – Nov 3" would read as two days.

## Buckets

- Buckets of an hour or longer, such as the bars of a bar chart, follow the user's time zone, which the UI takes from the browser.

**Why:** a user reads a daily bar as one of their own days.
Buckets shorter than an hour line up the same in any time zone with a whole-hour offset.

## Showing dates and times

- Show times in the user's time zone.
- Label anything shown in another time zone with the name of that zone, such as UTC.

**Why:** a user reads an unlabeled time as their own.

## Editing dates and times

- The value type decides which editor a value gets, and the value format sets the precision of a picker: minutes, unless the format shows seconds or milliseconds.
- Convert between a value and a picker with the conversion helpers of the picker components, never with an offset of your own.

**Why:** the type says what the value is, while the format only says how to show it.
A picker shows local time with the offset of its own date, so converting with any other offset moves the value.

## The current time

- In backend code, read the current time from `TimerService`, with `getNow()` or `getCurrentTimeMillis()`, never from `Instant.now()` or `System.currentTimeMillis()`.

**Why:** tests replace it with a pseudo clock, so code that depends on the time can be tested without waiting.

## Storage

- Do not add `TIMESTAMP` columns without a time zone.
- Do not use the server's time zone, `ZoneId.systemDefault()`, to give a stored value its meaning.
- Name database migration scripts after the date and time in UTC, as the [core `AGENTS.md`](https://github.com/openremote/core/blob/main/AGENTS.md#db-update-scripts) describes.

**Why:** the server's time zone can change, and a value stored in it cannot be read back without knowing which it was.
Migration scripts written in different time zones still run in the order they were written.

## Testing

- Test DST with an explicit time zone, as CI runs in UTC and does not catch it otherwise: `ct.use({ timezoneId })` in component tests, and an explicit JVM time zone in backend tests.
- A test fixture that imitates the backend carries an assumption about the server's time zone, so state it.

## Value types

| Value type                     | In JSON | Holds                                                              |
| ------------------------------ | ------- | ------------------------------------------------------------------ |
| `timestamp`                    | Number  | An instant, as epoch milliseconds                                  |
| `dateAndTime`                  | Number  | An instant, as epoch milliseconds                                  |
| `timestampISO8601`             | String  | An instant, as ISO 8601 with `Z` or an offset, returned as written |
| `timeDurationISO8601`          | String  | A duration, such as `PT1H`                                         |
| `periodDurationISO8601`        | String  | A calendar period, such as `P1M`                                   |
| `timeAndPeriodDurationISO8601` | String  | A calendar period and a duration together, such as `P1DT2H`        |
