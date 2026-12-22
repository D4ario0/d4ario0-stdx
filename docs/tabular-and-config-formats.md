# Data Formats at a Glance (/d4ario0-stdx/docs/tabular-and-config-formats)

Every parser returns a `Result` and every writer returns one too, because a value can be unserializable. Pick the module for your format:

| Format | Module | Recipe |
|---|---|---|
| JSON | `Json` | [Validating input](/d4ario0-stdx/docs/validating-input) |
| CSV | `Csv` | [Reading and writing CSV](/d4ario0-stdx/docs/csv) |
| XML | `Xml` | [Reading and writing XML](/d4ario0-stdx/docs/xml) |
| TOML | `Toml` | below |
| YAML | `Yaml` | below |
| PNG | `Png` | [`Png` reference](/d4ario0-stdx/docs/reference/encoding/Png) |
| UTF-8, UTF-16 | `Utf8`, `Utf16` | [Encoding bytes and text](/d4ario0-stdx/docs/encoding-bytes) |

## JSON [#json]

```ts twoslash
import { Json } from "@d4ario0/stdx";

Json.parse("{ nope"); // Err(JsonError)
Json.stringify({ port: 8080 }); // Ok('{"port":8080}')
```

To validate the shape too, see [Validating input](/d4ario0-stdx/docs/validating-input).

## TOML and YAML [#toml-and-yaml]

`parse` returns a `Result`, and `stringify` writes text back:

```ts twoslash
import { Toml, Yaml } from "@d4ario0/stdx";

const toml = Toml.parse('name = "std"\nport = 8080');
const yaml = Yaml.parse("name: std\nport: 8080");
```

## Reference [#reference]

[`Json`](/d4ario0-stdx/docs/reference/encoding/Json), [`Csv`](/d4ario0-stdx/docs/reference/encoding/Csv), [`Xml`](/d4ario0-stdx/docs/reference/encoding/Xml), [`Toml`](/d4ario0-stdx/docs/reference/encoding/Toml), [`Yaml`](/d4ario0-stdx/docs/reference/encoding/Yaml), [`Png`](/d4ario0-stdx/docs/reference/encoding/Png)