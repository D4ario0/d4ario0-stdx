# FileSystem (/d4ario0-stdx/docs/reference/node/FileSystem)

The Node implementation of the `@d4ario0/stdx` `FileSystem` port, on `node:fs/promises`. Also works in Bun
and Deno. Relative paths resolve from the working directory; `NodeFileSystem.at` scopes
every path to a root directory instead.

## Import [#import]

```ts
import { FileSystem } from "@d4ario0/stdx/Runtime/Node";
```

## Example [#example]

```ts twoslash
import { FileSystem } from "@d4ario0/stdx";

const fs = FileSystem.memory({ "/config/app.json": '{"port":8080}' });
const text = await FileSystem.readText(fs, "/config/app.json"); // Ok('{"port":8080}')
await fs.appendFile("/logs/app.log", "ready\n"); // Err: NotFound, /logs does not exist

// Pick the backend from config: "memory://", "file:///var/app" or "./data".
// import { NodeFileSystem } from "@d4ario0/stdx/Runtime/Node";
const open = (dataDir: string) => FileSystem.open(dataDir, {
  Memory: () => FileSystem.memory(),
  // File: ({ path }) => NodeFileSystem.at(path),
});
```

## Constants [#constants]

### `NodeFileSystem` [#nodefilesystem]

```ts
const NodeFileSystem: FileSystem & { readonly at: (root: string) => FileSystem; }
```

#### `NodeFileSystem.readFile` [#nodefilesystemreadfile]

```ts
NodeFileSystem.readFile(path: string): AsyncResult<Uint8Array, FileSystemError>
```

Read a whole file. The returned bytes are not shared with the adapter.

#### `NodeFileSystem.writeFile` [#nodefilesystemwritefile]

```ts
NodeFileSystem.writeFile(path: string, data: string | Uint8Array, options?: WriteOptions): AsyncResult<void, FileSystemError>
```

Create or replace a file.

#### `NodeFileSystem.appendFile` [#nodefilesystemappendfile]

```ts
NodeFileSystem.appendFile(path: string, data: string | Uint8Array, options?: Pick<WriteOptions, "mode">): AsyncResult<void, FileSystemError>
```

Append to a file, creating it if absent. No separator is added.

#### `NodeFileSystem.makeDirectory` [#nodefilesystemmakedirectory]

```ts
NodeFileSystem.makeDirectory(path: string): AsyncResult<void, FileSystemError>
```

Create a directory and any missing parents. An existing directory is not an error.

#### `NodeFileSystem.readDirectory` [#nodefilesystemreaddirectory]

```ts
NodeFileSystem.readDirectory(path: string): AsyncResult<string[], FileSystemError>
```

Names of a directory's direct children, in an unspecified order.

#### `NodeFileSystem.stat` [#nodefilesystemstat]

```ts
NodeFileSystem.stat(path: string): AsyncResult<FileInfo, FileSystemError>
```

#### `NodeFileSystem.at` [#nodefilesystemat]

```ts
NodeFileSystem.at(root: string): FileSystem
```

#### `NodeFileSystem.remove` [#nodefilesystemremove]

```ts
NodeFileSystem.remove(path: string, options?: { readonly recursive?: boolean; }): AsyncResult<void, FileSystemError>
```

Remove a file or an empty directory. `recursive` also removes a directory's contents.

`FileSystem` backed by `node:fs/promises`. `mode` is applied to new files, subject to the umask.
Use it with native paths directly, or call `at(root)` for a rooted instance, which is what
`FileSystem.open` should build for a `File` location.

**Example**

```ts twoslash
import { FileSystem } from "@d4ario0/stdx";
import { NodeFileSystem } from "@d4ario0/stdx/Runtime/Node";

const data = FileSystem.open("file:///var/app", { File: ({ path }) => NodeFileSystem.at(path) });
```