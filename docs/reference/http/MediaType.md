# MediaType (/d4ario0-stdx/docs/reference/http/MediaType)

Choose a MIME constant, parse a `Content-Type` header or check for JSON and XML
media types. The predicates accept `Headers.get` results and return `false`
for missing or malformed headers.

## Import [#import]

```ts
import { MediaType } from "@d4ario0/stdx";
// or from the subpath
import * as MediaType from "@d4ario0/stdx/Http/MediaType";
```

## Example [#example]

```ts twoslash
import { MediaType } from "@d4ario0/stdx";

MediaType.isJson("application/problem+json"); // true
MediaType.isXml("image/svg+xml"); // true
const type = MediaType.parse("text/csv; charset=utf-8").getOrThrow();
type.parameters.charset; // "utf-8"
```

## Functions [#functions]

### `parse` [#parse]

```ts
function parse(value: string | null | undefined): Result<Parsed, ParseError>
```

Parse one concrete media type. Quoted values may contain semicolons and
escaped characters. The first occurrence of each parameter wins.

**Returns** The parsed type or a `ParseError` for a missing, malformed or wildcard media type.

### `isJson` [#isjson]

```ts
function isJson(value: string | null | undefined): boolean
```

Recognize application/json and structured +json types, including problem details.

### `isXml` [#isxml]

```ts
function isXml(value: string | null | undefined): boolean
```

Recognize application/xml, text/xml and structured +xml types such as SVG.

## Classes [#classes]

### `ParseError` [#parseerror]

```ts
class ParseError extends TaggedError("MediaType.ParseError")<{
  message: string;
}>
new (props: { message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"MediaType.ParseError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |

A missing or malformed Content-Type header.

## Interfaces [#interfaces]

### `Parsed` [#parsed]

```ts
interface Parsed
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly type` | `string` |  |
| `readonly subtype` | `string` |  |
| `readonly essence` | `string` | The type/subtype without parameters. |
| `readonly parameters` | `Readonly<Record<string, string \| undefined>>` |  |

Type, subtype and parameter names are lowercase. Parameter values preserve case.

## Constants [#constants]

### `json` [#json]

```ts
const json: "application/json"
```

`application/json`.

### `problemJson` [#problemjson]

```ts
const problemJson: "application/problem+json"
```

`application/problem+json`.

### `xml` [#xml]

```ts
const xml: "application/xml"
```

`application/xml`.

### `yaml` [#yaml]

```ts
const yaml: "application/yaml"
```

`application/yaml`.

### `html` [#html]

```ts
const html: "text/html"
```

`text/html`.

### `text` [#text]

```ts
const text: "text/plain"
```

`text/plain`.

### `csv` [#csv]

```ts
const csv: "text/csv"
```

`text/csv`.

### `css` [#css]

```ts
const css: "text/css"
```

`text/css`.

### `javascript` [#javascript]

```ts
const javascript: "text/javascript"
```

`text/javascript`.

### `eventStream` [#eventstream]

```ts
const eventStream: "text/event-stream"
```

`text/event-stream`.

### `formUrlEncoded` [#formurlencoded]

```ts
const formUrlEncoded: "application/x-www-form-urlencoded"
```

`application/x-www-form-urlencoded`.

### `multipartFormData` [#multipartformdata]

```ts
const multipartFormData: "multipart/form-data"
```

`multipart/form-data`.

### `binary` [#binary]

```ts
const binary: "application/octet-stream"
```

`application/octet-stream`.

### `pdf` [#pdf]

```ts
const pdf: "application/pdf"
```

`application/pdf`.

### `zip` [#zip]

```ts
const zip: "application/zip"
```

`application/zip`.

### `svg` [#svg]

```ts
const svg: "image/svg+xml"
```

`image/svg+xml`.

### `png` [#png]

```ts
const png: "image/png"
```

`image/png`.

### `jpeg` [#jpeg]

```ts
const jpeg: "image/jpeg"
```

`image/jpeg`.

### `webp` [#webp]

```ts
const webp: "image/webp"
```

`image/webp`.