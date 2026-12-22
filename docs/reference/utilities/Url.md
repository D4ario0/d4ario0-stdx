# Url (/d4ario0-stdx/docs/reference/utilities/Url)

Parse URLs, join paths, compare origins, edit query parameters without mutation and convert
`file:` URLs to and from native paths.
Path and query edits preserve string references as strings and return new objects for `URL` inputs.

Parsing follows the WHATWG URL standard, the same rules the platform `URL` uses. Failures are
returned as a `Result` with a `ParseError`.

## Import [#import]

```ts
import { Url } from "@d4ario0/stdx";
// or from the subpath
import * as Url from "@d4ario0/stdx/Url";
```

## Example [#example]

```ts twoslash
import { Url } from "@d4ario0/stdx";

const items = Url.parse("https://api.example.com/v1/items");
if (items.ok) Url.withQuery(items.value, { page: "2", tag: ["a", "b"] });
// https://api.example.com/v1/items?page=2&tag=a&tag=b
```

## Functions [#functions]

### `parse` [#parse]

```ts
function parse(v: string, base?: string | URL): Result<URL, ParseError>
```

Resolve a reference against an optional base using native URL rules. An absolute reference
does not need a base, but a supplied base must still be valid.

| Parameter | Description |
| --- | --- |
| `v` | The URL string or relative reference. |
| `base` | The base URL that a relative reference resolves against. |

**Returns** The parsed `URL` or a `ParseError` for an invalid URL or base, or a relative reference without a base.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.parse("/docs?x=1", "https://example.com/app/"); // Ok(https://example.com/docs?x=1)
Url.parse("not a url"); // Err(ParseError)
```

### `isSameOrigin` [#issameorigin]

```ts
function isSameOrigin(a: URL, b: URL): boolean
```

Check whether two URLs share a scheme, host and port. URLs with an opaque origin (reported as `"null"`,
such as `data:` URLs) are never equal, even to themselves.

| Parameter | Description |
| --- | --- |
| `a` | The first URL. |
| `b` | The second URL. |

**Returns** `true` when both have the same non-opaque origin.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.isSameOrigin(new URL("https://a.test/x"), new URL("https://a.test/y")); // true
Url.isSameOrigin(new URL("https://a.test/"), new URL("http://a.test/")); // false
```

### `parseQuery` [#parsequery]

```ts
function parseQuery(value: string): URLSearchParams
```

Parse a query string with or without its leading question mark.

### `getParam` [#getparam]

```ts
function getParam(params: URLSearchParams, name: string): string | undefined
```

Read the first occurrence, preserving empty strings.

### `setQuery` [#setquery]

```ts
function setQuery(params: URLSearchParams, fields: Query): URLSearchParams
```

Replace fields in a copy. Scalar replacements retain their original position.

### `stringifyQuery` [#stringifyquery]

```ts
function stringifyQuery(fields: Query): string
```

Encode query fields without a leading question mark.

### `toRecord` [#torecord]

```ts
function toRecord(params: URLSearchParams): Record<string, string[]>
```

Group all values per key, including duplicates, in a prototype-free record.

### `decodeQuery` [#decodequery]

```ts
function decodeQuery<S extends Schema.StandardSchemaV1>(schema: S, params: URLSearchParams): Result<Schema.InferOutput<S>, Schema.SchemaError | Schema.ValidatorError | Schema.AsyncSchemaError>
```

Validate grouped values, including an array for each single-valued field.

**Returns** The validated value, `SchemaError` for reported issues, `AsyncSchemaError`
for a promise, or `ValidatorError` if validation throws.

### `getQuery` [#getquery]

```ts
function getQuery(value: URL | string): Record<string, string[]>
```

Read the query of an absolute URL or relative reference as grouped values.

### `withQuery` [#withquery]

```ts
function withQuery(value: URL, fields: Query): URL
function withQuery(value: string, fields: Query): string
function withQuery(value: string | URL, fields: Query): string | URL
```

Merge fields into an absolute URL or relative reference, preserving the fragment.

### `withoutQuery` [#withoutquery]

```ts
function withoutQuery(value: URL, keys?: readonly string[]): URL
function withoutQuery(value: string, keys?: readonly string[]): string
function withoutQuery(value: string | URL, keys?: readonly string[]): string | URL
```

Remove every occurrence of the given keys, or the whole query if omitted.

### `join` [#join]

```ts
function join(base: URL, ...paths: string[]): URL
function join(base: string, ...paths: string[]): string
function join(base: URL | string, ...paths: string[]): URL | string
```

Append path fragments before the base query and hash. Only slashes at the
join boundaries are collapsed. Escape query and hash delimiters in paths.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.join("/api/?lang=en", "/users", "42"); // "/api/users/42?lang=en"
```

### `toFilePath` [#tofilepath]

```ts
function toFilePath(url: URL | string, options?: FilePathOptions): Result<string, ParseError | FilePathError>
```

Convert a `file:` URL to a native absolute path, decoding percent-escapes.
POSIX accepts an empty or `localhost` host. Windows maps `file:///C:/x` to `C:\x` and
`file://server/share/x` to `\\server\share\x`.

**Returns** The path, `ParseError` for an invalid URL string, or `FilePathError` for another
scheme, a remote host on POSIX, an encoded separator, a NUL byte or a malformed escape.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.toFilePath("file:///var/my%20app/data"); // Ok("/var/my app/data")
Url.toFilePath("file:///C:/Users/me", { windows: true }); // Ok("C:\\Users\\me")
```

### `fromFilePath` [#fromfilepath]

```ts
function fromFilePath(path: string, options?: FilePathOptions): Result<URL, FilePathError>
```

Convert a native absolute path to a `file:` URL. Characters with URL meaning (`%`, `?`, `#`)
are escaped; the URL parser encodes the rest. Relative paths fail: `@d4ario0/stdx` has no working directory.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.fromFilePath("/var/my app/#1").map(url => url.href); // Ok("file:///var/my%20app/%231")
Url.fromFilePath("\\\\server\\share\\x", { windows: true }).map(url => url.href); // Ok("file://server/share/x")
```

### `dataUrl` [#dataurl]

```ts
function dataUrl(mediaType: string, data: string | Uint8Array): string
```

Build a `data:` URL. Text is percent-encoded, which keeps SVG and other markup short; bytes are
base64-encoded. The media type is written as given, so include parameters such as
`charset=utf-8` yourself.

**Example**

```ts twoslash
import { Url } from "@d4ario0/stdx";
// ---cut---
Url.dataUrl("image/svg+xml", "<svg/>"); // "data:image/svg+xml,%3Csvg%2F%3E"
Url.dataUrl("image/png", new Uint8Array([0x89, 0x50, 0x4e, 0x47])); // "data:image/png;base64,iVBORw=="
```

## Classes [#classes]

### `ParseError` [#parseerror]

```ts
class ParseError extends TaggedError("Url.ParseError")<{
  cause: unknown;
  message: string;
}>
new (props: { cause: unknown; message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Url.ParseError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `cause` | `unknown` |  |

Parsing failed because the input or base was not a valid URL.

### `FilePathError` [#filepatherror]

```ts
class FilePathError extends TaggedError("Url.FilePathError")<{
  input: string;
  message: string;
  cause?: unknown;
}>
new (props: { input: string; message: string; cause?: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Url.FilePathError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |
| `cause?` | `unknown` |  |

A `file:` URL could not be converted to a native path, or a path to a `file:` URL.

## Interfaces [#interfaces]

### `FilePathOptions` [#filepathoptions]

```ts
interface FilePathOptions
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly windows?` | `boolean \| undefined` |  |

Path conventions for `toFilePath` and `fromFilePath`. Defaults to POSIX; `@d4ario0/stdx`
cannot detect the host OS portably, so pass `windows: true` on Windows hosts.

## Types [#types]

### `Query` [#query]

```ts
type Query = Readonly<Record<string, Scalar | readonly Scalar[] | null | undefined>>;
```

Arrays repeat a key, null and empty arrays remove it, and undefined skips it.

## Constants [#constants]

### `UrlParams` [#urlparams]

```ts
const UrlParams: { readonly parse: (value: string) => URLSearchParams; readonly stringify: (fields: Query) => string; readonly get: (params: URLSearchParams, name: string) => string | undefined; readonly set: (params:
```

#### `UrlParams.parse` [#urlparamsparse]

```ts
UrlParams.parse(value: string): URLSearchParams
```

#### `UrlParams.stringify` [#urlparamsstringify]

```ts
UrlParams.stringify(fields: Query): string
```

#### `UrlParams.get` [#urlparamsget]

```ts
UrlParams.get(params: URLSearchParams, name: string): string | undefined
```

#### `UrlParams.set` [#urlparamsset]

```ts
UrlParams.set(params: URLSearchParams, fields: Query): URLSearchParams
```

#### `UrlParams.toRecord` [#urlparamstorecord]

```ts
UrlParams.toRecord(params: URLSearchParams): Record<string, string[]>
```

#### `UrlParams.decode` [#urlparamsdecode]

```ts
UrlParams.decode<S extends Schema.StandardSchemaV1>(schema: S, params: URLSearchParams): Result<Schema.InferOutput<S>, Schema.SchemaError | Schema.ValidatorError | Schema.AsyncSchemaError>
```

Query-only helpers for native URLSearchParams.