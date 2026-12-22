# IpInterface (/d4ario0-stdx/docs/reference/net/IpInterface)

An address together with its prefix, as an interface is written: `192.0.2.5/24`. Unlike an `Ip.Network`,
which must be the network address itself, an interface keeps its host bits. `parse` and `make` build one,
`format` writes it back, and `network` gives the containing network, with the host bits cleared. Failures are
`NetError`.

## Import [#import]

```ts
import { IpInterface } from "@d4ario0/stdx";
// or from the subpath
import * as IpInterface from "@d4ario0/stdx/Net/IpInterface";
```

## Example [#example]

```ts twoslash
import { IpInterface, Ip } from "@d4ario0/stdx";

const nic = IpInterface.parse("192.0.2.5/24").getOrThrow();
Ip.formatNetwork(IpInterface.network(nic)); // "192.0.2.0/24"
```

## Functions [#functions]

### `make` [#make]

```ts
function make(address: Ip.Address, prefix: number): Result<IpInterface, NetError>
```

Pair an address with a prefix.

**Returns** The interface, or `InvalidNetwork` if the prefix is out of range for the address version.

### `parse` [#parse]

```ts
function parse(text: string): Result<IpInterface, NetError>
```

Parse `address/prefix`. Host bits may be set.

**Returns** The interface, `InvalidAddress` for the address part, or `InvalidNetwork` for the prefix.

### `format` [#format]

```ts
function format(value: IpInterface): string
```

Write `address/prefix` with the canonical address form.

### `network` [#network]

```ts
function network(value: IpInterface): Ip.Network
```

The network the interface belongs to: host bits cleared.

## Interfaces [#interfaces]

### `IpInterface` [#ipinterface]

```ts
interface IpInterface
```

| Member | Type | Description |
| --- | --- | --- |
| `readonly address` | `Ip.Address` |  |
| `readonly prefix` | `number` |  |

An address and a prefix length (0 to 32 for IPv4, 0 to 128 for IPv6).