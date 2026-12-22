# Hash (/d4ario0-stdx/docs/reference/core/Hash)

Structural hashing for values you compare with `Equals`. `Hash.hash(value)` returns a number: values that
are equal under `Equals` always return the same one, and different values usually do not. Equal hashes do
not prove equality, so confirm with `Equals.equals`.

A class defines its own hash with the `Hash.symbol` method, as `Data.Class` does, and it must agree with its
equality. This is a process-local hash for in-memory lookups. It is not a cryptographic hash and its values
are not meant to be stored or compared across runs: for fingerprints use `Crypto.Hash`.

## Import [#import]

```ts
import { Hash } from "@d4ario0/stdx";
// or from the subpath
import * as Hash from "@d4ario0/stdx/Hash";
```

## Example [#example]

```ts twoslash
import { Hash } from "@d4ario0/stdx";

Hash.hash({ id: 7 }) === Hash.hash({ id: 7 }); // true
```

## Functions [#functions]

### `isHash` [#ishash]

```ts
function isHash(value: unknown): value is Hash
```

Check for a custom hash method.

### `fields` [#fields]

```ts
function fields(value: object, visit?: (value: unknown) => number): number
```

Hash own enumerable fields in any insertion order, pairing each key with its value.

### `hash` [#hash]

```ts
function hash(value: unknown): number
```

Compute a process-local 32-bit hash for use in collections. Always confirm a
match with `Equal.equals`. Cyclic structures share a fallback hash.

**Example**

```ts twoslash
import { Hash } from "@d4ario0/stdx";
Hash.hash({ a: 1, b: 2 }) === Hash.hash({ b: 2, a: 1 }); // true
```

## Interfaces [#interfaces]

### `Hash` [#hash-1]

```ts
interface Hash
```

Implement alongside value equality. Equal instances must produce equal hashes.

## Constants [#constants]

### `symbol` [#symbol]

```ts
const symbol: typeof symbol
```

Protocol key for a custom numeric hash.