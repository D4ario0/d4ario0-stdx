# Using Browser APIs (/d4ario0-stdx/docs/browser)

Import the browser adapters from `@d4ario0/stdx/Runtime/Browser`. They are never exported from the root, so server code cannot pull them in by accident.

## Clipboard [#clipboard]

```ts twoslash
import { Clipboard } from "@d4ario0/stdx/Runtime/Browser";

declare const button: HTMLButtonElement;
declare function toast(message: string): void;

button.onclick = async () => {
  const copied = await Clipboard.writeText("npm i @d4ario0/stdx");
  if (!copied.ok) toast(copied.error.message);
};
```

Browsers expose the clipboard only in secure contexts. Most allow writes only during a user gesture while the document has focus. A refused read or write becomes `PermissionDenied`.

## Location [#location]

Pass a `timeout`. Without one the browser can wait forever:

```ts twoslash
import { Geolocation } from "@d4ario0/stdx/Runtime/Browser";

const here = await Geolocation.current({ timeout: 10_000 });
if (here.ok) console.log(here.value.coords.latitude, here.value.coords.longitude);
```

`Geolocation.watch` returns a `Ref`. The browser's watch starts with the first subscriber and stops with the last:

```ts twoslash
import { Geolocation } from "@d4ario0/stdx/Runtime/Browser";

const position = Geolocation.watch({ enableHighAccuracy: true });
const stop = position.subscribe(r => {
  if (r?.ok) console.log(r.value.coords);
});
stop();
```

## Permissions [#permissions]

Read a state without triggering the prompt. `watch` returns a `Ref` that follows the state:

```ts twoslash
import { Permissions } from "@d4ario0/stdx/Runtime/Browser";

const geo = Permissions.watch("geolocation");
const stop = geo.subscribe(r => {
  if (r?.ok && r.value === "prompt") console.log("ask first");
});
stop();
```

Supported names differ per browser. An unknown name becomes `UnsupportedPermission`.

## Printing [#printing]

```ts twoslash
import { Print } from "@d4ario0/stdx/Runtime/Browser";

declare const invoice: HTMLElement;

Print.printElement(invoice);
```

`printElement` keeps the page's styles and hides everything except the element. A fixed or sticky ancestor can still clip it.

## Camera [#camera]

`Camera.start` opens a camera into a `<video>`. A stale `deviceId` or an unmet constraint falls back to `facing`, then to any camera. Permission and in-use errors fail at once:

```ts twoslash
import { Camera } from "@d4ario0/stdx/Runtime/Browser";

declare const video: HTMLVideoElement;

const camera = await Camera.start(video, { facing: "environment" });
if (!camera.ok) console.log(camera.error._tag);
else camera.value.stop();
```

## Reference [#reference]

[`Camera`](/d4ario0-stdx/docs/reference/browser/Camera), [`Clipboard`](/d4ario0-stdx/docs/reference/browser/Clipboard), [`Geolocation`](/d4ario0-stdx/docs/reference/browser/Geolocation), [`Permissions`](/d4ario0-stdx/docs/reference/browser/Permissions), [`Print`](/d4ario0-stdx/docs/reference/browser/Print)