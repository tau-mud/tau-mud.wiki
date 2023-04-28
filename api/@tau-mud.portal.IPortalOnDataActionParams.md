# Interface: IPortalOnDataActionParams

[@tau-mud/portal](../wiki/@tau-mud.portal).IPortalOnDataActionParams

The parameters for the [Portal](../wiki/@tau-mud.portal.Portal) `onData` action.

## Hierarchy

- `IOnSocketDataActionParams`

  ↳ **`IPortalOnDataActionParams`**

## Table of contents

### Properties

- [data](../wiki/@tau-mud.portal.IPortalOnDataActionParams#data)
- [id](../wiki/@tau-mud.portal.IPortalOnDataActionParams#id)

## Properties

### data

• **data**: `string` \| `Buffer`

The data that was received from the connection.

#### Inherited from

IOnSocketDataActionParams.data

#### Defined in

[moleculer-telnet/node_modules/moleculer-tcp/index.d.ts:90](https://github.com/fugufish/moleculer-tcp/blob/02213f5/index.d.ts#L90)

___

### id

• **id**: `string`

The connection ID. This should be a UUID.

#### Inherited from

IOnSocketDataActionParams.id

#### Defined in

[moleculer-telnet/node_modules/moleculer-tcp/index.d.ts:28](https://github.com/fugufish/moleculer-tcp/blob/02213f5/index.d.ts#L28)
