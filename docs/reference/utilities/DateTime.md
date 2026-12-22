# DateTime (/d4ario0-stdx/docs/reference/utilities/DateTime)

Parse text into standard `Temporal` values, with a typed error instead of a thrown `RangeError`.
`parseDate`, `parseTime`, `parseDateTime`, `parseZonedDateTime`, `parseInstant` and `parseDuration` each take
ISO 8601 text and return a `Result` of the matching Temporal type and a parser-specific error that keeps the
original `input` and the `cause`. Once you hold the value, use Temporal's own API for arithmetic,
comparison, formatting and time zone conversion: this module adds only parsing.

`Temporal` itself is exported from the package root: the runtime's own when it exists, a bundled polyfill
otherwise.

## Import [#import]

```ts
import { DateTime } from "@d4ario0/stdx";
// or from the subpath
import * as DateTime from "@d4ario0/stdx/DateTime";
```

## Example [#example]

```ts twoslash
import { DateTime } from "@d4ario0/stdx";

const date = DateTime.parseDate("2024-02-29");
if (date.ok) date.value.add({ days: 1 }).toString(); // "2024-03-01"
```

## Functions [#functions]

### `parseDate` [#parsedate]

```ts
function parseDate(input: string): Result<Temporal.PlainDate, Errors.DateError>
```

Parse a calendar date, such as `2024-02-29`.

**Returns** `DateError` if the input cannot be parsed, including the original text and cause.

### `parseTime` [#parsetime]

```ts
function parseTime(input: string): Result<Temporal.PlainTime, Errors.TimeError>
```

Parse a wall-clock time, such as `14:30`.

**Returns** `TimeError` if the input cannot be parsed, including the original text and cause.

### `parseDateTime` [#parsedatetime]

```ts
function parseDateTime(input: string): Result<Temporal.PlainDateTime, Errors.DateTimeError>
```

Parse a local date and time without assigning a time zone.

**Returns** `DateTimeError` if the input cannot be parsed, including the original text and cause.

### `parseZonedDateTime` [#parsezoneddatetime]

```ts
function parseZonedDateTime(input: string): Result<Temporal.ZonedDateTime, Errors.ZonedDateTimeError>
```

Parse a date and time with a bracketed zone, such as `2024-02-29T14:30[America/Guayaquil]`.

**Returns** `ZonedDateTimeError` if the input cannot be parsed, including the original text and cause.

### `parseInstant` [#parseinstant]

```ts
function parseInstant(input: string): Result<Temporal.Instant, Errors.InstantError>
```

Parse an exact instant with a UTC designator or numeric offset.

**Returns** `InstantError` if the input cannot be parsed, including the original text and cause.

### `parseDuration` [#parseduration]

```ts
function parseDuration(input: string): Result<Temporal.Duration, Errors.DurationError>
```

Parse an ISO duration or a signed sequence of elapsed units, such as
`5 minutes`, `-1h30m` or `1.5 seconds`. Units run from weeks to nanoseconds.
A human-readable day is 24 hours. Use `P1D` for a calendar day.

**Returns** `DurationError` if the input cannot be parsed, including the original text and cause.

## Classes [#classes]

### `DateError` [#dateerror]

```ts
class DateError extends TaggedError("DateTime.DateError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.DateError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseDate`.

### `TimeError` [#timeerror]

```ts
class TimeError extends TaggedError("DateTime.TimeError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.TimeError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseTime`.

### `DateTimeError` [#datetimeerror]

```ts
class DateTimeError extends TaggedError("DateTime.DateTimeError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.DateTimeError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseDateTime`.

### `ZonedDateTimeError` [#zoneddatetimeerror]

```ts
class ZonedDateTimeError extends TaggedError("DateTime.ZonedDateTimeError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.ZonedDateTimeError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseZonedDateTime`.

### `InstantError` [#instanterror]

```ts
class InstantError extends TaggedError("DateTime.InstantError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.InstantError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseInstant`.

### `DurationError` [#durationerror]

```ts
class DurationError extends TaggedError("DateTime.DurationError")<ParseFailure>
new (props: ParseFailure)
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"DateTime.DurationError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause` | `unknown` |  |

The input could not be parsed by `parseDuration`.