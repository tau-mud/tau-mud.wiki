# Namespace: config

[@tau-mud/core](../wiki/@tau-mud.core).config

## Table of contents

### Interfaces

- [IPlugin](../wiki/@tau-mud.core.config.IPlugin)
- [ITauOptions](../wiki/@tau-mud.core.config.ITauOptions)
- [ITauSettings](../wiki/@tau-mud.core.config.ITauSettings)

### Functions

- [Configure](../wiki/@tau-mud.core.config#configure)

## Functions

### Configure

▸ **Configure**(`nodeID`, `...optionsList`): `BrokerOptions`

Configure a Tau MUD process.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nodeID` | `string` | The node ID of the process. If the `unique` option is set to `true`, the nodeID will remain unchanged this will enforce only a single copy of the process to run on the same cluster. If the `unique` option is set to `false` or is not set, the nodeID will be appended with the process ID of the current process. This will allow multiple copies of the process to run on the same cluster. |
| `...optionsList` | [`ITauOptions`](../wiki/@tau-mud.core.config.ITauOptions)[] | - |

#### Returns

`BrokerOptions`

#### Defined in

[packages/core/src/config/Configure.ts:19](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/config/Configure.ts#L19)
