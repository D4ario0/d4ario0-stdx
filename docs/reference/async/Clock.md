# Clock (/d4ario0-stdx/docs/reference/async/Clock)

Time as a value you can swap. A `Clock` reads wall time (`now`) and elapsed time (`monotonic`) and waits
(`sleep`), so code that takes a clock can run against the system clock in production and a `Clock.manual()` in
tests, where time moves only when you `advance` it and `sleep` waits without a real timer.

Delays are non-negative milliseconds or fixed Temporal durations (hours and smaller, no calendar units);
anything else is an `InvalidDuration` error, and a cancelled wait is `Interrupted`. Long waits are split to
respect the host's 32-bit timer limit, so a delay of days works.

## Import [#import]

```ts
import { Clock } from "@d4ario0/stdx";
// or from the subpath
import * as Clock from "@d4ario0/stdx/Async/Clock";
```

## Example [#example]

```ts twoslash
import { Clock } from "@d4ario0/stdx";

const clock = Clock.manual();
const wait = clock.sleep(100);
clock.advance(100);
await wait; // Ok(undefined), without a real timer
```

## Functions [#functions]

### `milliseconds` [#milliseconds]

```ts
function milliseconds(delay: Delay): Result<number, InvalidDuration>
```

Convert fixed elapsed time to milliseconds, including fractional milliseconds.

**Returns** `InvalidDuration` for negative, non-finite or out-of-range delays or calendar units.

### `now` [#now]

```ts
function now(): Temporal.Instant
```

Read system wall time at millisecond resolution.

### `monotonic` [#monotonic]

```ts
function monotonic(): number
```

Read elapsed milliseconds relative to the host performance clock’s origin.

### `sleep` [#sleep]

```ts
function sleep(delay: Delay, signal?: AbortSignal): AsyncResult<void, InvalidDuration | Interrupted>
```

Wait for a delay or cancellation. Long waits are split to respect the host's signed 32-bit timer limit.

**Returns** `InvalidDuration` for an invalid delay or `Interrupted` if the signal cancels the wait.

### `manual` [#manual]

```ts
function manual(start?: Temporal.Instant): Manual
```

An isolated clock starting at the Unix epoch by default, with no real timers.

## Classes [#classes]

### `InvalidDuration` [#invalidduration]

```ts
class InvalidDuration extends TaggedError("Clock.InvalidDuration")<{
  message: string;
}>
new (props: { message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Clock.InvalidDuration"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |

The delay is negative, non-finite, outside the safe millisecond range or uses calendar units.

### `Interrupted` [#interrupted]

```ts
class Interrupted extends TaggedError("Clock.Interrupted")<{}>
new ()
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Clock.Interrupted"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |

The signal cancelled the wait before its deadline.

## Interfaces [#interfaces]

### `Clock` [#clock]

```ts
interface Clock
```

| Member | Type | Description |
| --- | --- | --- |
| `now` | `(): Temporal.Instant` | Read the current wall-clock instant. |
| `monotonic` | `(): number` | Milliseconds from a clock-specific origin. Only compare readings of the same clock. |
| `sleep` | `(delay: Delay, signal?: AbortSignal): AsyncResult<void, InvalidDuration \| Interrupted>` | Wait for a fixed delay, returning `Interrupted` on cancellation or `InvalidDuration` for an invalid delay. |

Wall and monotonic readings with cancellable waits.

### `Manual` [#manual-1]

```ts
interface Manual
```

| Member | Type | Description |
| --- | --- | --- |
| `advance` | `(delay: Delay): Result<void, InvalidDuration>` | Advance both readings atomically, resolving due waits in deadline order. |
| `now` | `(): Temporal.Instant` | Read the current wall-clock instant. |
| `monotonic` | `(): number` | Milliseconds from a clock-specific origin. Only compare readings of the same clock. |
| `sleep` | `(delay: Delay, signal?: AbortSignal): AsyncResult<void, InvalidDuration \| Interrupted>` | Wait for a fixed delay, returning `Interrupted` on cancellation or `InvalidDuration` for an invalid delay. |

An isolated clock that moves only when explicitly advanced.

## Types [#types]

### `Delay` [#delay]

```ts
type Delay = number | Temporal.Duration;
```

Elapsed milliseconds or a fixed duration without calendar units.

## Constants [#constants]

### `system` [#system]

```ts
const system: Clock
```

#### `system.now` [#systemnow]

```ts
system.now(): Temporal.Instant
```

Read the current wall-clock instant.

#### `system.monotonic` [#systemmonotonic]

```ts
system.monotonic(): number
```

Milliseconds from a clock-specific origin. Only compare readings of the same clock.

#### `system.sleep` [#systemsleep]

```ts
system.sleep(delay: Delay, signal?: AbortSignal): AsyncResult<void, InvalidDuration | Interrupted>
```

Wait for a fixed delay, returning `Interrupted` on cancellation or `InvalidDuration` for an invalid delay.

Use the host wall clock, performance clock and timers together.