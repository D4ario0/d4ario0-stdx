# NodeCrypto.Hash (/d4ario0-stdx/docs/reference/node/NodeCrypto-Hash)

Synchronous digests on `node:crypto`, with a wider set than Web Crypto: SHA-1, SHA-256, SHA-384, SHA-512,
SHA3-256, SHA3-512, MD5 and RIPEMD-160. SHA-1, MD5 and RIPEMD-160 are legacy: use them only for formats that
require them. Text is hashed as UTF-8 and the result is a plain `Uint8Array`. An unknown algorithm is an
`InvalidArgument` error. For portable code that also runs in browsers and Workers, use `Crypto.Hash`.

## Import [#import]

```ts
import { NodeCrypto } from "@d4ario0/stdx/Runtime/Node";
```

## Example [#example]

```ts twoslash
import { Hex } from "@d4ario0/stdx";
import { NodeCrypto } from "@d4ario0/stdx/Runtime/Node";

const hex = NodeCrypto.Hash.digest("SHA-256", "abc").map(Hex.encode);
```

## Functions [#functions]

### `digest` [#digest]

```ts
function digest(algorithm: Algorithm, data: Input): Result<Uint8Array<ArrayBuffer>, CryptoError>
```

Hash a message. Text is UTF-8.

## Types [#types]

### `Algorithm` [#algorithm]

```ts
type Algorithm = keyof typeof names;
```

Resolves to:

```ts
type Algorithm =
  | "SHA-1"
  | "SHA-256"
  | "SHA-384"
  | "SHA-512"
  | "SHA3-256"
  | "SHA3-512"
  | "MD5"
  | "RIPEMD160";
```

Supported digests. `SHA-1`, `MD5` and `RIPEMD160` are legacy.