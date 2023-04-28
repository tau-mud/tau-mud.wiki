# Interface: IPortalWriteActionParams

[@tau-mud/portal](../wiki/@tau-mud.portal).[portal](../wiki/@tau-mud.portal.portal).IPortalWriteActionParams

The parameters for the [Base](../wiki/@tau-mud.portal.portal.Base) `write` actions.

## Hierarchy

- `IWriteActionParams`

  ↳ **`IPortalWriteActionParams`**

## Table of contents

### Properties

- [data](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams#data)
- [id](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams#id)

## Properties

### data

• **data**: `string` \| `Buffer`

Data to write to the connection.

#### Inherited from

IWriteActionParams.data

#### Defined in

[moleculer-telnet/node_modules/moleculer-tcp/index.d.ts:38](https://github.com/fugufish/moleculer-tcp/blob/02213f5/index.d.ts#L38)

___

### id

• **id**: `string`

The connection ID. This should be a UUID.

#### Inherited from

IWriteActionParams.id

#### Defined in

[moleculer-telnet/node_modules/moleculer-tcp/index.d.ts:28](https://github.com/fugufish/moleculer-tcp/blob/02213f5/index.d.ts#L28)
