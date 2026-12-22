# Cron (/d4ario0-stdx/docs/reference/async/Cron)

Parse calendar schedules, test instants and find previous or upcoming occurrences.
Five fields imply zero seconds. A sixth field goes first and specifies seconds.
The time zone defaults to UTC and repeated local times use the earlier instant by default.

## Import [#import]

```ts
import { Cron } from "@d4ario0/stdx";
// or from the subpath
import * as Cron from "@d4ario0/stdx/Async/Cron";
```

## Example [#example]

```ts twoslash
import { Cron } from "@d4ario0/stdx";

const daily = Cron.parse("0 9 * * *");
if (daily.ok) Cron.format(daily.value); // "0 9 * * *"
```

## Functions [#functions]

### `isCron` [#iscron]

```ts
function isCron(value: unknown): value is Cron
```

Check whether a value is a calendar created by this module.

### `isCronParseError` [#iscronparseerror]

```ts
function isCronParseError(value: unknown): value is CronParseError
```

Check whether a value is a schedule validation error.

### `parse` [#parse]

```ts
function parse(input: string, options?: Options): Result<Cron, CronParseError>
```

Parse five or six cron fields.

**Returns** A schedule or `CronParseError` for invalid fields, an invalid time zone or overlap policy, or an impossible date.

### `make` [#make]

```ts
function make(values: Fields & Options): Result<Cron, CronParseError>
```

Validate all fields before constructing a calendar. Empty iterables mean unrestricted.

**Returns** `CronParseError` if reading or validating the fields fails.

### `format` [#format]

```ts
function format(cron: Cron, options?: { includeSeconds?: boolean; }): string
```

Serialize the fields only. Preserve time zone and matching options separately.

### `equals` [#equals]

```ts
function equals(a: Cron, b: Cron): boolean
```

Compare calendar fields, time zones and matching options.

### `match` [#match]

```ts
function match(c: Cron, at: Temporal.Instant): boolean
```

Match at one-second resolution.

### `next` [#next]

```ts
function next(c: Cron, at?: Temporal.Instant): Result<Temporal.Instant, CronSearchError>
```

First occurrence strictly after the supplied instant.

**Returns** `CronSearchError` if no occurrence is found or the search exceeds the Temporal range.

### `prev` [#prev]

```ts
function prev(c: Cron, at?: Temporal.Instant): Result<Temporal.Instant, CronSearchError>
```

Last occurrence strictly before the supplied instant.

**Returns** `CronSearchError` if no occurrence is found or the search exceeds the Temporal range.

### `sequence` [#sequence]

```ts
function sequence(c: Cron, at?: Temporal.Instant): IterableIterator<Result<Temporal.Instant, CronSearchError>>
```

Stop after yielding the first search failure.

## Classes [#classes]

### `CronParseError` [#cronparseerror]

```ts
class CronParseError extends TaggedError("Cron.ParseError")<{
  input: string;
  message: string;
}>
new (props: { input: string; message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Cron.ParseError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |

The schedule has invalid fields, options or no possible calendar date.

### `CronSearchError` [#cronsearcherror]

```ts
class CronSearchError extends TaggedError("Cron.SearchError")<{
  message: string;
  cause?: unknown;
}>
new (props: { message: string; cause?: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Cron.SearchError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `cause?` | `unknown` |  |

No occurrence was found or the search exceeded the Temporal range.

## Interfaces [#interfaces]

### `Options` [#options]

```ts
interface Options
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly timeZone?` | `string \| undefined` |  |
| `readonly onDstOverlap?` | `DstOverlapPolicy \| undefined` |  |
| `readonly and?` | `boolean \| undefined` | Require both restricted day fields to match instead of either one. |

Settings for constructing a schedule.

## Types [#types]

### `DstOverlapPolicy` [#dstoverlappolicy]

```ts
type DstOverlapPolicy = "earlier" | "later" | "both";
```

Which occurrence of a repeated local time to use when clocks move back.

### `Cron` [#cron]

```ts
type Cron = Calendar;
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly timeZone` | `string` |  |
| `readonly onDstOverlap` | `DstOverlapPolicy` |  |
| `readonly and` | `boolean` |  |
| `readonly seconds` | `readonly number[]` |  |
| `readonly minutes` | `readonly number[]` |  |
| `readonly hours` | `readonly number[]` |  |
| `readonly days` | `readonly number[]` |  |
| `readonly months` | `readonly number[]` |  |
| `readonly weekdays` | `readonly number[]` |  |

A validated schedule with calendar fields and time zone rules.