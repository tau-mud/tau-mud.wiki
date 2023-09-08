# Module: @tau-mud/core

## Table of contents

### Namespaces

- [service](../wiki/@tau-mud.core.service)

### Interfaces

- [IPlugin](../wiki/@tau-mud.core.IPlugin)
- [ITauOptions](../wiki/@tau-mud.core.ITauOptions)
- [ITauSettings](../wiki/@tau-mud.core.ITauSettings)

### Functions

- [Configure](../wiki/@tau-mud.core#configure)

## Functions

### Configure

▸ **Configure**(`nodeID`, `options?`): `BrokerOptions`

Configure a Tau MUD process.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nodeID` | `string` | The node ID of the process. If the `unique` option is set to `true`, the nodeID will remain unchanged this will enforce only a single copy of the process to run on the same cluster. If the `unique` option is set to `false` or is not set, the nodeID will be appended with the process ID of the current process. This will allow multiple copies of the process to run on the same cluster. |
| `options` | [`ITauOptions`](../wiki/@tau-mud.core.ITauOptions) | The options to configure the process with. This is a superset of the [Moleculer BrokerOptions](https://moleculer.services/docs/0.14/broker.html#Broker-options). |

#### Returns

`BrokerOptions`

#### Defined in

[packages/core/src/Configure/Configure.ts:62](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/core/src/Configure/Configure.ts#L62)
