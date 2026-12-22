# MemoryAdapter (/d4ario0-stdx/docs/reference/unstable/MemoryAdapter)

<Callout type="warn" title="Unstable">
Not covered by semver: any release may change or remove this module.
</Callout>

In-process adapter for `KeyValueStore.make`, for tests and single-instance defaults.
It provides every optional callback, so the resulting store has `take` and `setIfAbsent`.

## Import [#import]

```ts
import { MemoryAdapter } from "@d4ario0/stdx/Unstable";
```

## Example [#example]

```ts twoslash
import { KeyValueStore, MemoryAdapter } from "@d4ario0/stdx/Unstable";

const store = KeyValueStore.make("Sessions", MemoryAdapter());
await store.set("a", "1", 10);
```

## Functions [#functions]

### `MemoryAdapter` [#memoryadapter]

```ts
function MemoryAdapter(options?: MemoryAdapterOptions): Required<KeyValueStoreArgs>
```

Create an adapter backed by a `Map`. Expired entries are dropped when read or listed.
Each call returns an independent store.

## Interfaces [#interfaces]

### `MemoryAdapterOptions` [#memoryadapteroptions]

```ts
interface MemoryAdapterOptions
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly clock?` | `Pick<Clock.Clock, "now"> \| undefined` | Source of wall-clock time. Defaults to `Clock.system`; pass `Clock.manual()` in tests. |

Options for `MemoryAdapter`.