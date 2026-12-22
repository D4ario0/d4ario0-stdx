# Deferred (/d4ario0-stdx/docs/reference/async/Deferred)

Coordinate asynchronous work with a value that can be completed once. Multiple
callers can await the same success or error. Use `poll` to inspect the outcome
without waiting, or `isDone` to check whether it has completed.

## Import [#import]

```ts
import { Deferred } from "@d4ario0/stdx";
// or from the subpath
import * as Deferred from "@d4ario0/stdx/Async/Deferred";
```

## Example [#example]

```ts twoslash
import { Deferred } from "@d4ario0/stdx";

const ready = Deferred.make<string>();
Deferred.succeed(ready, "ready");
const result = await Deferred.await(ready); // Ok("ready")
```

## Functions [#functions]

### `make` [#make]

```ts
function make<A, E = never>(): Deferred<A, E>
```

Create an incomplete deferred value.

### `isDeferred` [#isdeferred]

```ts
function isDeferred<A, E>(v: Deferred<A, E>): v is Deferred<A, E>
function isDeferred(v: unknown): v is Deferred<unknown, unknown>
```

Test whether a value is a deferred.

### `complete` [#complete]

```ts
function complete<A, E>(v: Deferred<A, E>, result: NoInfer<Result<A, E>>): boolean
```

Complete with a result, returning false if already completed.

### `succeed` [#succeed]

```ts
function succeed<A, E>(v: Deferred<A, E>, value: NoInfer<A>): boolean
```

Complete successfully, returning false if already completed.

### `fail` [#fail]

```ts
function fail<A, E>(v: Deferred<A, E>, error: NoInfer<E>): boolean
```

Complete with an error, returning false if already completed.

### `poll` [#poll]

```ts
function poll<A, E>(v: Deferred<A, E>): Result<A, E> | undefined
```

Return the completed result, or undefined if still pending.

### `isDone` [#isdone]

```ts
function isDone<A, E>(v: Deferred<A, E>): boolean
```

Check whether completion has occurred.

### `await` [#await]

```ts
function await<A, E>(v: Deferred<A, E>): AsyncResult<A, E>
```

## Interfaces [#interfaces]

### `Deferred` [#deferred]

```ts
interface Deferred<A, E = never>
```

A one-shot result that can be completed exactly once.