# Interface: IPortalSetControllerActionParams

[@tau-mud/portal](../wiki/@tau-mud.portal).IPortalSetControllerActionParams

The parameters for the [Portal](../wiki/@tau-mud.portal.Portal) `setController` action.

## Hierarchy

- [`IPortalActionParams`](../wiki/@tau-mud.portal.IPortalActionParams)

  ↳ **`IPortalSetControllerActionParams`**

## Table of contents

### Properties

- [controller](../wiki/@tau-mud.portal.IPortalSetControllerActionParams#controller)
- [id](../wiki/@tau-mud.portal.IPortalSetControllerActionParams#id)

## Properties

### controller

• **controller**: `string`

The name of the controller to set.

#### Defined in

[tau-mud/packages/portal/src/Portal/Portal.ts:81](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/Portal/Portal.ts#L81)

___

### id

• **id**: `string`

The connection ID. This should be a UUID.

#### Inherited from

[IPortalActionParams](../wiki/@tau-mud.portal.IPortalActionParams).[id](../wiki/@tau-mud.portal.IPortalActionParams#id)

#### Defined in

[moleculer-telnet/node_modules/moleculer-tcp/index.d.ts:28](https://github.com/fugufish/moleculer-tcp/blob/02213f5/index.d.ts#L28)
