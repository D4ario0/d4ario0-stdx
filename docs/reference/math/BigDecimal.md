# BigDecimal (/d4ario0-stdx/docs/reference/math/BigDecimal)

Parse decimal text, add, subtract and multiply exactly, or divide to a chosen precision.
Use `fromNumber` for a finite JavaScript number and `parse` to preserve the original digits.

Values represent `coefficient × 10^-scale`. Trailing zeros are removed so equal values
compare structurally equal.

## Import [#import]

```ts
import { BigDecimal } from "@d4ario0/stdx";
// or from the subpath
import * as BigDecimal from "@d4ario0/stdx/Math/BigDecimal";
```

## Example [#example]

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";

const price = BigDecimal.parse("19.99").getOrThrow();
const total = price.mul(BigDecimal.fromInt(3n)).map(p => p.add(BigDecimal.parse("0.03").getOrThrow()));
total.map(t => t.toString()); // Ok("60")
```

## Functions [#functions]

### `make` [#make]

```ts
function make(coefficient: bigint, scale?: number): Result<BigDecimal, MathError>
```

Create `coefficient × 10^-scale`. Trailing zeros are removed down to scale -100000, so `make(100n, 2)` equals `make(1n)`.

**Returns** The decimal, or `InvalidInput` if `scale` is not an integer within ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.make(1999n, 2); // Ok(19.99)
```

### `fromInt` [#fromint]

```ts
function fromInt(value: bigint): BigDecimal
function fromInt(value: number): Result<BigDecimal, MathError>
```

Convert an integer to an exact decimal. A `bigint` always succeeds.
A `number` must be a safe integer, otherwise the result is `InvalidInput`.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.fromInt(3n).toString(); // "3"
BigDecimal.fromInt(1.5);           // Err(InvalidInput)
```

### `parse` [#parse]

```ts
function parse(text: string): Result<BigDecimal, MathError>
```

Parse decimal text, optionally signed and with an exponent. No whitespace, no `NaN` or `Infinity`.

**Returns** The exact decimal, or `Parse` for malformed text or a scale outside ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.parse("-1.50e2").getOrThrow().toString(); // "-150"
```

### `fromNumber` [#fromnumber]

```ts
function fromNumber(value: number): Result<BigDecimal, MathError>
```

Convert a finite number using its shortest round-trip spelling, so `0.1` becomes exactly `0.1`.

**Returns** The decimal, or `InvalidInput` for `NaN` and infinities.

### `sum` [#sum]

```ts
function sum(values: Iterable<BigDecimal>): BigDecimal
```

Add values exactly. An empty input gives `zero`.

## Classes [#classes]

### `BigDecimal` [#bigdecimal]

```ts
class BigDecimal extends Data.Class<{ coefficient: bigint; scale: number }>
new (props: { coefficient: bigint; scale: number; })
```

| Member | Type | Description |
| --- | --- | --- |
| `add` | `(other: BigDecimal): BigDecimal` | Add without rounding. |
| `sub` | `(other: BigDecimal): BigDecimal` | Subtract `other` without rounding. |
| `mul` | `(other: BigDecimal): Result<BigDecimal, MathError>` | Multiply without rounding. Check the sum of the operand scales before normalization. |
| `div` | `(other: BigDecimal, options: { scale: number; rounding?: Rounding; }): Result<BigDecimal, MathError>` | Divide and round to `scale` fractional digits. |
| `round` | `(scale: number, rounding?: Rounding): Result<BigDecimal, MathError>` | Round to `scale` fractional digits. A negative scale rounds to tens, hundreds and so on. A value with fewer digits is returned unchanged. |
| `neg` | `(): BigDecimal` | Flip the sign. |
| `abs` | `(): BigDecimal` | Return the magnitude. |
| `sign` | `(): -1 \| 0 \| 1` | Return `-1` for negative values, `0` for zero or `1` for positive values. |
| `isZero` | `(): boolean` | Check whether the coefficient is zero. |
| `compare` | `(other: BigDecimal): -1 \| 0 \| 1` | Order two values. `-1` if this is smaller, `1` if larger, `0` if equal. |
| `toNumber` | `(): number` | The nearest `number`. Large or very precise values lose precision. |
| `toString` | `(): string` | Format without an exponent or redundant fractional zeros, as in `"0.05"` or `"1200"`. |
| `toFixed` | `(scale: number, rounding?: Rounding): Result<string, MathError>` | Format with exactly `scale` fractional digits, treating a negative scale as zero. |
| `toJSON` | `(): string` | Serialize as a decimal string to avoid floating-point conversion. |
| `coefficient` | `bigint` |  |
| `scale` | `number` |  |

**Static members**

| Member | Type | Description |
| --- | --- | --- |
| `is` | `<T extends Value>(this: abstract new (...args: never[]) => T, value: unknown): value is T` |  |

An immutable decimal number. Build one with `make`, `parse` or `fromNumber`.

## Types [#types]

### `Rounding` [#rounding]

```ts
type Rounding =
  | "down"
  | "up"
  | "floor"
  | "ceil"
  | "halfUp"
  | "halfDown"
  | "halfEven"
  | "halfCeil"
  | "halfFloor";
```

How to pick an integer when a quotient is not exact. The `java.math.RoundingMode` names, plus
`halfCeil` and `halfFloor`.

- `down`: toward zero, like the native `/`.
- `up`: away from zero.
- `floor`: toward negative infinity.
- `ceil`: toward positive infinity.
- `halfUp`: to the nearest integer, ties away from zero.
- `halfDown`: to the nearest integer, ties toward zero.
- `halfEven`: to the nearest integer, ties to the even neighbour (banker's rounding).
- `halfCeil`: to the nearest integer, ties toward positive infinity.
- `halfFloor`: to the nearest integer, ties toward negative infinity.

## Constants [#constants]

### `zero` [#zero]

```ts
const zero: BigDecimal
```

#### `zero.coefficient` [#zerocoefficient]

```ts
zero.coefficient: bigint
```

#### `zero.scale` [#zeroscale]

```ts
zero.scale: number
```

#### `zero.add` [#zeroadd]

```ts
zero.add(other: BigDecimal): BigDecimal
```

Add without rounding.

#### `zero.sub` [#zerosub]

```ts
zero.sub(other: BigDecimal): BigDecimal
```

Subtract `other` without rounding.

#### `zero.mul` [#zeromul]

```ts
zero.mul(other: BigDecimal): Result<BigDecimal, MathError>
```

Multiply without rounding. Check the sum of the operand scales before normalization.

**Returns** The product, or `InvalidInput` if that scale leaves ±100000. Normalization stops at scale -100000.

#### `zero.div` [#zerodiv]

```ts
zero.div(other: BigDecimal, options: { scale: number; rounding?: Rounding; }): Result<BigDecimal, MathError>
```

Divide and round to `scale` fractional digits.

| Parameter | Description |
| --- | --- |
| `options.scale` | Fractional digits kept in the result. May be negative to round to tens, hundreds and so on. |
| `options.rounding` | Defaults to `"halfEven"`. |

**Returns** The rounded quotient, `DivisionByZero` for a zero divisor or `InvalidInput` for an invalid scale.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
const one = BigDecimal.fromInt(1n);
one.div(BigDecimal.fromInt(3n), { scale: 4 }).getOrThrow().toString(); // "0.3333"
```

#### `zero.round` [#zeroround]

```ts
zero.round(scale: number, rounding?: Rounding): Result<BigDecimal, MathError>
```

Round to `scale` fractional digits. A negative scale rounds to tens, hundreds and so on.
A value with fewer digits is returned unchanged.

**Returns** The rounded value, or `InvalidInput` if `scale` is not an integer within ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.parse("2.675").flatMap(d => d.round(2)); // Ok(2.68)
```

#### `zero.neg` [#zeroneg]

```ts
zero.neg(): BigDecimal
```

Flip the sign.

#### `zero.abs` [#zeroabs]

```ts
zero.abs(): BigDecimal
```

Return the magnitude.

#### `zero.sign` [#zerosign]

```ts
zero.sign(): -1 | 0 | 1
```

Return `-1` for negative values, `0` for zero or `1` for positive values.

#### `zero.isZero` [#zeroiszero]

```ts
zero.isZero(): boolean
```

Check whether the coefficient is zero.

#### `zero.compare` [#zerocompare]

```ts
zero.compare(other: BigDecimal): -1 | 0 | 1
```

Order two values. `-1` if this is smaller, `1` if larger, `0` if equal.

#### `zero.toNumber` [#zerotonumber]

```ts
zero.toNumber(): number
```

The nearest `number`. Large or very precise values lose precision.

#### `zero.toString` [#zerotostring]

```ts
zero.toString(): string
```

Format without an exponent or redundant fractional zeros, as in `"0.05"` or `"1200"`.

#### `zero.toFixed` [#zerotofixed]

```ts
zero.toFixed(scale: number, rounding?: Rounding): Result<string, MathError>
```

Format with exactly `scale` fractional digits, treating a negative scale as zero.

**Returns** The text, or `InvalidInput` if `scale` is not an integer within ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.parse("2.5").map(d => d.toFixed(2)); // Ok("2.50")
```

#### `zero.toJSON` [#zerotojson]

```ts
zero.toJSON(): string
```

Serialize as a decimal string to avoid floating-point conversion.

The value `0`.

### `one` [#one]

```ts
const one: BigDecimal
```

#### `one.coefficient` [#onecoefficient]

```ts
one.coefficient: bigint
```

#### `one.scale` [#onescale]

```ts
one.scale: number
```

#### `one.add` [#oneadd]

```ts
one.add(other: BigDecimal): BigDecimal
```

Add without rounding.

#### `one.sub` [#onesub]

```ts
one.sub(other: BigDecimal): BigDecimal
```

Subtract `other` without rounding.

#### `one.mul` [#onemul]

```ts
one.mul(other: BigDecimal): Result<BigDecimal, MathError>
```

Multiply without rounding. Check the sum of the operand scales before normalization.

**Returns** The product, or `InvalidInput` if that scale leaves ±100000. Normalization stops at scale -100000.

#### `one.div` [#onediv]

```ts
one.div(other: BigDecimal, options: { scale: number; rounding?: Rounding; }): Result<BigDecimal, MathError>
```

Divide and round to `scale` fractional digits.

| Parameter | Description |
| --- | --- |
| `options.scale` | Fractional digits kept in the result. May be negative to round to tens, hundreds and so on. |
| `options.rounding` | Defaults to `"halfEven"`. |

**Returns** The rounded quotient, `DivisionByZero` for a zero divisor or `InvalidInput` for an invalid scale.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
const one = BigDecimal.fromInt(1n);
one.div(BigDecimal.fromInt(3n), { scale: 4 }).getOrThrow().toString(); // "0.3333"
```

#### `one.round` [#oneround]

```ts
one.round(scale: number, rounding?: Rounding): Result<BigDecimal, MathError>
```

Round to `scale` fractional digits. A negative scale rounds to tens, hundreds and so on.
A value with fewer digits is returned unchanged.

**Returns** The rounded value, or `InvalidInput` if `scale` is not an integer within ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.parse("2.675").flatMap(d => d.round(2)); // Ok(2.68)
```

#### `one.neg` [#oneneg]

```ts
one.neg(): BigDecimal
```

Flip the sign.

#### `one.abs` [#oneabs]

```ts
one.abs(): BigDecimal
```

Return the magnitude.

#### `one.sign` [#onesign]

```ts
one.sign(): -1 | 0 | 1
```

Return `-1` for negative values, `0` for zero or `1` for positive values.

#### `one.isZero` [#oneiszero]

```ts
one.isZero(): boolean
```

Check whether the coefficient is zero.

#### `one.compare` [#onecompare]

```ts
one.compare(other: BigDecimal): -1 | 0 | 1
```

Order two values. `-1` if this is smaller, `1` if larger, `0` if equal.

#### `one.toNumber` [#onetonumber]

```ts
one.toNumber(): number
```

The nearest `number`. Large or very precise values lose precision.

#### `one.toString` [#onetostring]

```ts
one.toString(): string
```

Format without an exponent or redundant fractional zeros, as in `"0.05"` or `"1200"`.

#### `one.toFixed` [#onetofixed]

```ts
one.toFixed(scale: number, rounding?: Rounding): Result<string, MathError>
```

Format with exactly `scale` fractional digits, treating a negative scale as zero.

**Returns** The text, or `InvalidInput` if `scale` is not an integer within ±100000.

**Example**

```ts twoslash
import { BigDecimal } from "@d4ario0/stdx";
// ---cut---
BigDecimal.parse("2.5").map(d => d.toFixed(2)); // Ok("2.50")
```

#### `one.toJSON` [#onetojson]

```ts
one.toJSON(): string
```

Serialize as a decimal string to avoid floating-point conversion.

The value `1`.