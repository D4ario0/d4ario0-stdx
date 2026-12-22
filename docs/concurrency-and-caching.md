# Limiting Concurrency and Caching (/d4ario0-stdx/docs/concurrency-and-caching)

## Limiting parallel work [#limiting-parallel-work]

A semaphore hands out permits. `withPermits` releases them for you:

```ts twoslash
import { Semaphore } from "@d4ario0/stdx";

const pool = Semaphore.make(2).getOrThrow();
const answer = await Semaphore.withPermits(pool, 1, () => 42); // Ok(42)
```

Requests wait in arrival order.

## Passing work between tasks [#passing-work-between-tasks]

A queue is first in, first out. A full `bounded` queue makes producers wait, `dropping` rejects new items and `sliding` replaces the oldest:

```ts twoslash
import { Queue } from "@d4ario0/stdx";

const jobs = Queue.bounded<string>(1);
if (jobs.ok) {
  const batch = Queue.collect(jobs.value);
  await Queue.offerAll(jobs.value, ["build", "test"]);
  Queue.end(jobs.value);
  const items = await batch;
  if (items.ok) console.log(items.value);
}
```

```text title="Output"
[ 'build', 'test' ]
```

<Callout type="warn" title="Start the consumer first">
Start a consumer before awaiting an offer that could exceed the free space, or the producer can wait forever.
</Callout>

## Sharing one result [#sharing-one-result]

A `Deferred` completes once and every caller can await it:

```ts twoslash
import { Deferred } from "@d4ario0/stdx";

const ready = Deferred.make<string>();
Deferred.succeed(ready, "ready");
const result = await Deferred.await(ready); // Ok("ready")
```

## Caching [#caching]

`Cache` is a bounded least-recently-used cache with an optional time to live:

```ts twoslash
import { Cache } from "@d4ario0/stdx";

const cache = Cache.make<string, number>({ capacity: 100, ttl: 60_000 }).getOrThrow();
Cache.set(cache, "answer", 42);
Cache.get(cache, "answer"); // 42
```

## Reference [#reference]

[`Semaphore`](/d4ario0-stdx/docs/reference/async/Semaphore), [`Queue`](/d4ario0-stdx/docs/reference/async/Queue), [`Deferred`](/d4ario0-stdx/docs/reference/async/Deferred), [`Cache`](/d4ario0-stdx/docs/reference/utilities/Cache)