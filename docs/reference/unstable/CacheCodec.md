# CacheCodec (/d4ario0-stdx/docs/reference/unstable/CacheCodec)

<Callout type="warn" title="Unstable">
Not covered by semver: any release may change or remove this module.
</Callout>

Convert cached values to and from what a store holds. `passThroughCodec` stores
values as-is, `jsonCodec` stores JSON text, and `schemaCodec` stores JSON
text and validates it on read.

Dates go through JSON as ISO strings. Cache `Temporal.Instant` values, whose `toJSON` is
ISO 8601, and parse them back in the schema. `cacheAside` treats a decode failure as a
miss, so entries that no longer match the schema reload.

## Import [#import]

```ts
import { CacheCodec } from "@d4ario0/stdx/Unstable";
```

## Example [#example]

```ts twoslash
import { DateTime, Temporal } from "@d4ario0/stdx";
import { schemaCodec } from "@d4ario0/stdx/Unstable";
import * as v from "valibot";

const Seen = v.object({ at: v.pipe(v.string(), v.transform(iso => DateTime.parseInstant(iso).getOrThrow())) });
const codec = schemaCodec(Seen);
const decoded = codec.decode(codec.encode({ at: Temporal.Instant.from("2024-01-02T03:04:05Z") }));
if (decoded.ok) decoded.value.at.epochMilliseconds; // 1704164645000
```

## Functions [#functions]

### `schemaCodec` [#schemacodec]

```ts
function schemaCodec<S extends StandardSchemaV1>(schema: S): CacheCodec<StandardSchemaV1.InferOutput<S>, string>
```

Store the schema's input as JSON text and validate it on read. The encoded value must
serialize to something the schema accepts: a `Temporal.Instant` becomes its ISO string,
which the schema parses back. Async schemas fail to decode.

## Interfaces [#interfaces]

### `CacheCodec` [#cachecodec]

```ts
interface CacheCodec<T, Stored = unknown>
```

| Member | Type | Description |
| --- | --- | --- |
| `encode` | `(value: T): Stored` |  |
| `decode` | `(stored: Stored): Result<T, CacheDecodeError>` | Rebuild the value. Return a failure for entries this codec does not recognise. |

Converts a value of type `T` to a stored representation and back.

## Constants [#constants]

### `passThroughCodec` [#passthroughcodec]

```ts
const passThroughCodec: CacheCodec<any, any>
```

#### `passThroughCodec.encode` [#passthroughcodecencode]

```ts
passThroughCodec.encode(value: any): any
```

#### `passThroughCodec.decode` [#passthroughcodecdecode]

```ts
passThroughCodec.decode(stored: any): Result<any, CacheDecodeError>
```

Rebuild the value. Return a failure for entries this codec does not recognise.

Store values unchanged. Only valid for values that are already strings, because stores hold
strings. Decoding performs no validation. Prefer `jsonCodec` or `schemaCodec`.

### `jsonCodec` [#jsoncodec]

```ts
const jsonCodec: CacheCodec<any, string>
```

#### `jsonCodec.encode` [#jsoncodecencode]

```ts
jsonCodec.encode(value: any): string
```

#### `jsonCodec.decode` [#jsoncodecdecode]

```ts
jsonCodec.decode(stored: string): Result<any, CacheDecodeError>
```

Rebuild the value. Return a failure for entries this codec does not recognise.

Store values as JSON text for string-only stores. Decoding does not validate, so
`Date` and `Temporal` values come back as ISO strings. Use `schemaCodec` to revive them.