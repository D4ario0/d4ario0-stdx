# Clipboard (/d4ario0-stdx/docs/reference/browser/Clipboard)

The async Clipboard API (`navigator.clipboard`) with failures as values.

Browsers expose it only in secure contexts (HTTPS or localhost). Reads usually need a permission
prompt, and most browsers only allow writes during a user gesture while the document has focus.
Both rejections arrive as `NotAllowedError` and become `PermissionDenied`.

## Import [#import]

```ts
import { Clipboard } from "@d4ario0/stdx/Runtime/Browser";
```

## Example [#example]

```ts twoslash
import { Clipboard } from "@d4ario0/stdx/Runtime/Browser";

function copyOnClick(button: HTMLButtonElement) {
  button.onclick = async () => {
    const copied = await Clipboard.writeText("npm i @d4ario0/stdx");
    if (!copied.ok) console.warn(copied.error.message);
  };
}
```

## Functions [#functions]

### `readText` [#readtext]

```ts
function readText(): AsyncResult<string, Unsupported | PermissionDenied | Failed>
```

Read the clipboard as plain text.

### `writeText` [#writetext]

```ts
function writeText(text: string): AsyncResult<void, Unsupported | PermissionDenied | Failed>
```

Replace the clipboard with plain text.

### `read` [#read]

```ts
function read(): AsyncResult<ClipboardItems, Unsupported | PermissionDenied | Failed>
```

Read every clipboard item, each with its MIME types. Get the data with `item.getType(type)`.

### `write` [#write]

```ts
function write(items: readonly ClipboardItem[]): AsyncResult<void, Unsupported | PermissionDenied | Failed>
```

Replace the clipboard with rich items, for example
`new ClipboardItem({ "image/png": blob, "text/plain": alt })`.
Browsers guarantee only `text/plain`, `text/html` and `image/png`.

## Classes [#classes]

### `Unsupported` [#unsupported]

```ts
class Unsupported extends TaggedError("Clipboard.Unsupported")<{ message: string }>
new (props: { message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Clipboard.Unsupported"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |

`navigator.clipboard` is missing: an insecure context, a non-browser runtime or an old browser.

### `PermissionDenied` [#permissiondenied]

```ts
class PermissionDenied extends TaggedError("Clipboard.PermissionDenied")<{
  message: string;
  cause: unknown;
}>
new (props: { message: string; cause: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Clipboard.PermissionDenied"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `cause` | `unknown` |  |

The browser refused access: permission denied, no user gesture, or the document lacks focus.

### `Failed` [#failed]

```ts
class Failed extends TaggedError("Clipboard.Failed")<{ message: string; cause: unknown }>
new (props: { message: string; cause: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Clipboard.Failed"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `cause` | `unknown` |  |

Any other rejection, such as a `DataError` for an item the browser cannot encode.

## Types [#types]

### `ClipboardError` [#clipboarderror]

```ts
type ClipboardError = Unsupported | PermissionDenied | Failed;
```