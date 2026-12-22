# Quick Start (/d4ario0-stdx/docs/quick-start)

```npm
npm i @d4ario0/stdx
```

`@d4ario0/stdx` ships TypeScript source, so run it with a bundler or a runtime that loads TypeScript, such as a recent Node with type stripping. Everything else builds on one idea: a function that can fail for an expected reason returns a `Result` instead of throwing.

## The Result type [#the-result-type]

```ts
type Result<Value, Err> = Ok<Value> | Error<Err>;
```

`Ok` carries a `value` and has `ok: true`. `Error` carries a typed `error` and has `ok: false`. That shape is a discriminated union: check `ok` and TypeScript knows which side you are on. Every way a program can fail is in its type, so the compiler shows you each one before production does.

Because a `Result` is a plain value, you can work with it in whichever style reads best.

## Go-like checks [#go-like-checks]

Check, and return early:

```ts twoslash
import { Base64 } from "@d4ario0/stdx";

function readAttachment(encoded: string) {
  const decoded = Base64.decode(encoded);
  if (!decoded.ok) return decoded.error;
  return decoded.value;
}
```

A function that cannot fail, such as `Str.trim`, returns a plain value.

## Rust-like chains [#rust-like-chains]

When each step feeds the next, chain them. `map` transforms the value, `flatMap` runs a step that returns another `Result`, and `fold` turns both outcomes into one value. A failure skips every remaining step:

```ts twoslash
import { Num, Url } from "@d4ario0/stdx";

const quantity = (link: string) =>
  Url.parse(link)
    .map(url => url.searchParams.get("qty") ?? "1")
    .flatMap(Num.parseInteger)
    .fold(
      count => `Quantity: ${count}`,
      error => `Invalid quantity: ${error.message}`,
    );

quantity("https://shop.example/cart?qty=3");
```

```text title="Output"
Quantity: 3
```

`Url` and `Num` know nothing about each other. They chain because both return a `Result`.

## Generators [#generators]

For several steps in a row, `Result.fn` reads like plain TypeScript. Put `yield*` in front of anything that can fail, and handle the failure once at the end:

```ts twoslash
import { Csv, Num, Result, Str } from "@d4ario0/stdx";

const totalQuantity = Result.fn("totalQuantity")(function* (csv: string) {
  const rows = yield* Csv.parse(csv, { headers: true });
  let total = 0;
  for (const row of rows) {
    total += yield* Num.parseInteger(Str.trim(row.quantity ?? ""));
  }
  return total;
});
// (csv: string) => Result<number, Csv.CsvError | Num.ParseError>
```

The error type is the union of every step that can fail, and every error has a `_tag` so you can respond to each one differently. The name you pass becomes the function's `name` and `this.name` inside the body. [Composing steps](/d4ario0-stdx/docs/composing-steps) covers it, and `Result.gen` for a one-off flow.

## Import less [#import-less]

Every module is also a subpath, such as `import * as Str from "@d4ario0/stdx/Str"`. See [Imports and subpaths](/d4ario0-stdx/docs/imports).

## What to read next [#what-to-read-next]

1. [Philosophy](/d4ario0-stdx/docs/philosophy): what `@d4ario0/stdx` is for and what it leaves out.
2. [Errors as values](/d4ario0-stdx/docs/errors-as-values), [Composing steps](/d4ario0-stdx/docs/composing-steps) and [Narrowing and matching](/d4ario0-stdx/docs/narrowing-and-matching).
3. Recipes in the sidebar: CSV, HTTP, cryptography, dates, streams and more.

If you already know Effect, [std and Effect](/d4ario0-stdx/docs/effect) compares the two.